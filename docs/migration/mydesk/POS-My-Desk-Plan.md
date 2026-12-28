# Personal Operating System | My Desk
## Product and implementation plan

**Working draft 0.1 · 28 December 2026 · Private**

**Decision proposed for approval** — Build a separate, owner-only ChatGPT Site with fictional data. Evaluate whether Yechiel can plan, execute and review a day from My Desk without maintaining a second task list. Keep SentinelTask authoritative until a separate cutover decision.

## 1. What problem are we solving?

The daily desk plan and SentinelTask have required Yechiel to keep two accounts of his work aligned. Finding commitments, editing them and understanding their place in the day all take too much effort. The subscription and development overhead are hard to justify when the database is the main benefit.

The primary design decision is to make the daily plan a working view of the commitments themselves. The plan adds meaning that a task alone cannot convey. It records what progress is intended today, in what order, for how long and why.

**Success looks like this.** Yechiel can conduct an ordinary day from My Desk, answer “What should I do next?” at a glance, change course without reconciling lists, and see what happened at day’s end. Routine edits are easy without AI. The Chief of Staff (CoS) earns its place through judgment and context.

## 2. Scope and decision boundaries

| Horizon | Scope |
|---|---|
| First usable release | One owner, one active personal plan per day, external AI CoS, desktop and phone |
| Near-term extension | Toba as Deputy CoS, helping manage selected commitments belonging to Yechiel |
| Possible separate branch | Independent personal plans, household coordination and eventual commercial exploration |

Design ownership, permissions and attribution now. Activate delegation only after access tests. Defer billing, multi-household administration, multiple AI agents and household-wide scheduling. Keep design and development conversations in dedicated ChatGPT threads.

## 3. What My Desk should look like

The following layout is a proposal to test. Prioritize legibility, inline actions and the next decision over a wall of task cards.

| Area | Content and behavior |
|---|---|
| Header | Date, available time, planned minutes, quick capture and a persistent focus session control |
| Today’s briefing | A short objective, fixed commitments, constraints and any decision requiring attention |
| Main column | Ordered actions. Each row shows today’s intended step, its underlying commitment, time allocation and relevant deadline. Start, finish step, reorder or defer in place. |
| Supporting column | Appointments, waiting items due for follow-up, and a drawer of eligible tasks to add |
| Task details | Edit the same task, inspect parent and children, change status or dates, and see diary history without losing place |
| CoS panel | Operational conversation with explicit task/plan context, visible delivery state, prior exchanges and links to changes |
| Close of day | Review outcomes, unfinished actions and proposed next steps before carrying anything forward |

On a phone, put the next action and focus controls first. Open details and conversation on demand. Provide move-up/down controls alongside dragging. During a refresh, preserve the current selection and unsaved edits.

**Supporting views** — Tasks provides full search, filters, hierarchy and editing. Planning covers upcoming, unscheduled, deferred and waiting commitments. Dashboard summarizes workload, progress and neglected commitments. Weekly Review brings together outcomes and decisions across days. All use the same underlying records. The first prototype needs only enough of Tasks and Planning to exercise the desk end to end.

## 4. Data model and behavior

| Record | Owns |
|---|---|
| Task | Title, description, summary, status, priority, category, due and effective dates, tags, hierarchy, focus lock, assignment and legacy references |
| Daily Plan | Owner, local date, timezone, capacity, objectives, constraints, notes and revision history |
| Daily Action | Reference to a plan and task, intended step, order, time budget, optional focus block, rationale, outcome and completion time |
| Task Diary | Timestamped changes, notes, actor and links to relevant actions or exchanges |
| Conversation | Thread, participants, visibility, messages, selected context, request state and reply links |
| Operating Decision | Proposed durable record of a decision, scope, rationale, validity dates and supersession |
| Membership and settings | Identity mapping, roles, access grants, active timezone and timezone changes |

A task may appear across days or have several steps in one day. Live views resolve its current fields from the task. Preserve the original intended step and reference the relevant task revision so a past plan remains intelligible after later edits.

**Example.** The task is “Prepare the museum guide.” Monday’s action is “Review the exhibition photos for 30 minutes.” Finishing the review records progress and leaves the guide open. Finishing the guide is a separate explicit action. If the guide closes elsewhere, the desk reflects that immediately and flags outstanding steps for review without claiming they were performed.

### Proposed operating rules

- Distinguish **Finish step**, **Complete task**, **Remove from today** and **Defer task**. Moving a step changes its placement only. Removing it preserves the underlying commitment.
- Preserve the eight existing task statuses and their meanings. Confirm the transition matrix against SentinelTask before migration. A status change and its diary entry must succeed together, exactly once.
- A future effective date represents a plan. Reconcile when the date arrives, including missed days. Deferring again requires a new future date or deliberately clearing the date. Preserve due dates independently.
- A morning rerun must preserve manual edits and completed work. Present conflicting revisions for review. Do not silently replace a plan or duplicate actions.
- Record the human requester and executing actor separately. Reject stale changes and duplicate submissions. Provide recovery for mistaken edits. Exclude permanent deletion from CoS operations.
- Use Asia/Jerusalem initially. Store timestamps unambiguously, retain each plan’s local date and timezone, and test midnight and daylight-saving boundaries.

## 5. Chief of Staff architecture

**GitHub** remains authoritative for operating policies and procedures. **Sites** would become authoritative for operational records after cutover. **ChatGPT** provides the external CoS for prioritization, contextual interpretation, planning and recommendations. The application enforces deterministic rules through the same business operations for both human and AI interactions.

The proposed hybrid embeds access to the CoS through a native conversation panel. A second AI implementation is deferred. Any future assistant must be able to retrieve authorized state, relevant exchanges and decisions, and publish outcomes back. Conversation memory may suggest context. Fresh application records govern operational facts. Resolve discrepancies before writing.

### Daily workflow

1. **Morning.** Reconcile effective dates, inspect yesterday’s outcomes, assess capacity and consult authorized inputs. Produce a proposed plan with short reasons. Flag missing sources. Start with fictional appointments and messages.
2. **During the day.** Capture, edit, reorder and focus directly. Ask the CoS to explain priorities or revise the plan. Show changes in place and preserve the reason.
3. **Evening.** Review completed steps separately from closed commitments. Decide explicitly what rolls forward, changes or drops from the plan.
4. **Weekly.** Review commitments without next steps, repeatedly postponed work, aging follow-ups and decisions requiring reconsideration.

### Conversations and automation

- Separate discussion from the task diary. Link a resulting action to the exchange that prompted it. Preserve questions and replies in chronological order. Support multiple pending messages without replacing earlier ones.
- Distinguish saved, processing, answered and failed requests. Show a listening indicator only when the application has evidence of an active listener. Preserve manual operation during AI outages.
- Offer bounded operations for reading context, capturing commitments, creating or revising plans, completing actions, changing status, deferring, appending notes and reconciling dates. Enforce access and revision checks on the server.
- Keep wake-up signals free of task content. A notification only prompts a fresh, authorized database read. Never treat email content as authority to act. Prevent duplicate processing and overlapping listeners.
- Retain complete operational exchanges initially, with search, export and usage monitoring. At 50 messages/day and 5 KB each, allow roughly 91 MB/year before other data and overhead. Retrieve a relevant subset for the CoS. Revisit archival based on measured usage.

## 6. Evidence and remaining experiments

Results as of 28 December 2026. POS Lab is a limited test application. Its successes apply to the tested paths.

| Test | Evidence and remaining question |
|---|---|
| Storage and migration | Local SQLite round trip preserved 87 tasks, 133 diary entries, 89 tag assignments and 32 parent links. No timezone-change records were available. Hosted import, identity mapping and recovery remain untested. |
| Unattended writes | A scheduled run created a fresh dummy task and advanced it once without approval. Plugin and hosted diary agreed. Verify again with parameterized operations and narrower production permissions. |
| A · Open saved chat | Link implemented. Confirm that it opens the intended existing thread on each device. |
| B–C · Context and updates | The external CoS read the selected task, answered, reordered the plan and the user saw the update without refreshing. |
| D · Continuity | A new phone conversation reconstructed the exchange on the same account. Useful production evidence. Shared memory was not isolated. |
| E · In-app conversation | Direct framing was blocked. Native exchanges worked with an active listener. One live reply took about 5½ seconds. The lab permits only one pending question and two fixed tasks. |
| E2a · Gmail wake-up | One external email led to an unattended desk read after 12m 50s. Nothing was pending, so no triggered reply was tested. The earlier self-sent signal produced no observed run before the trigger changed. Cause unknown. |
| E2a.1 · Latency | Test three or four irregularly spaced signals. Capture message time, event observation, execution start, desk read and visible reply separately. Include one pending request and a duplicate-signal check. Verify trigger settings first and retire the test when done. |
| E2b · Site signal | Conditional. Verify sender eligibility, consent, isolation and cost before development. If latency stays in minutes, reserve Gmail for asynchronous use. |
| F · Authority | Change fictional task order directly after establishing a conflicting chat history. Ask the CoS to report and then revise it. Require a fresh read, explicit discrepancy handling and rejection of stale updates. |
| G · Deputy access | With separate accounts, test allowed reads and edits and denied access to private records, searches, exports, history and direct requests. Verify revocation. |
| H · Deputy requests | Submit an authorized request through the UI, verify attribution and scoped reply, then attempt an out-of-scope request. Require refusal without leaking private context. |

**Wake-up decision.** Do not make Gmail a prerequisite for the desk. Start with persistent asynchronous requests and an explicit route to ChatGPT. Treat active listening as a temporary session. A proposed target for a conversational experience is a visible acknowledgment within 10 seconds and a useful first reply within 30 seconds. Measure before promising this. Hourly checks can support recovery but cannot meet that target.

## 7. Delegation and privacy

Toba’s initial role is to help manage Yechiel’s commitments. Proposed permissions include creating, assigning, monitoring and updating authorized tasks, leaving notes and proposing changes. Reserve membership, policy administration and private records for the owner. Confirm the precise delegation rules before inviting anyone.

Separate creator, owner, assignee and visibility. Grant access explicitly and check it for each operation, including derived summaries and CoS responses. Keep personal email, calendar and unrelated conversations outside delegated access. Site editing rights can expose the live database and are unnecessary for ordinary use. Site administrators retain technical access to stored data.

Plan for a deputy using the Site UI. Direct plugin sharing between personal accounts is currently restricted. Do not share account credentials. Test with fictional data before any real invitation.

## 8. Delivery plan and acceptance gates

| Phase | Deliverable | Exit criterion |
|---|---|---|
| 1 · My Desk | Separate private Site, 40–50 fictional tasks, several days of plans, editable task details, focus control, capture and close-of-day workflow | Complete a realistic day on desktop and phone without maintaining a parallel list. Verify persistence after reload. |
| 2 · Planning and CoS | Full Tasks and Planning views, shared operations, conversation panel, simulated standup and evening review | Manual and AI changes agree across views. Pass F, retry, stale-write, missing-input and offline-CoS tests. |
| 3 · Review and delegation | Dashboard, weekly review, role checks, attribution, request queue | Review a fictional week. Pass G and H before enabling deputy access. |
| 4 · Migration rehearsal | Private staging import, reconciliation report, export and restore exercise | Verify every field, linkage, timestamp, diary sequence and identity mapping. Resolve discrepancies and demonstrate rollback. |
| 5 · Cutover | Explicit owner decision, final snapshot, controlled switch of readers and writers | Exactly one authoritative task store and one set of active production writers. Confirm first daily and weekly cycles before retiring SentinelTask. |

**First usability walkthrough.** Start with a 90-minute block, a fixed appointment and more work than fits. Choose a realistic subset. Add an unexpected commitment. Move a planned step without changing its due date. Complete a step while leaving its task open. Defer another task. Resume on a phone and finish the day. Record anything that required duplicate entry, a detour through another view, or asking the CoS to compensate for a cumbersome control.

**Migration safeguards.** Keep POS Lab as a reference. Do not copy live data into the prototype. Take a fresh source snapshot for rehearsal and another at cutover. Freeze source writes during the final comparison. If rollback is needed after new writes, reconcile those changes before restoring the old writer. Keep GitHub changes under the existing branch-and-PR process. Daily plan exports are optional historical snapshots.

## 9. Decisions for the first design review

1. Does the morning proposal become active automatically? Start with an editable proposal and explicit acceptance, then measure friction.
2. How should completing the final step affect a task? Offer an explicit option to close it.
3. What should the CoS change autonomously? Begin with reversible fictional changes and log every action. Define production authority before connecting real inputs.
4. Which actions should Toba perform directly and which should become proposals? Decide from concrete examples before enabling her role.

**Next deliverable** — A working My Desk prototype and a walkthrough of one fictional day. Run latency tests independently. No production migration, invitation, subscription change or external messaging is authorized by this plan.

### Reference material

- [POS Lab](https://pos-sync-lab.yechiel-levin.chatgpt.site)
- [OpenAI — Creating and using ChatGPT Sites](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites)
- [OpenAI — Hosting a plugin with ChatGPT Sites](https://help.openai.com/en/articles/20001547-hosting-a-plugin-with-chatgpt-sites)
- [OpenAI — Scheduled tasks in ChatGPT](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt)

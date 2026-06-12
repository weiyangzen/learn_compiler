# Research: sources/linux/security/apparmor/include/task.h

## Purpose
This header defines per-task AppArmor transition state, task-label helper APIs, ptrace/signal/user-namespace permission bits, and task-related mediation declarations.

## Important APIs/data structures
`struct aa_task_ctx` lives in the task LSM blob and tracks the label at `no_new_privs`, an on-exec label, a previous label for hat/profile return, and a transition token. Helpers allocate, duplicate, free, and clear this state. Ptrace masks distinguish tracing, reading, being traced, and being read. `AA_SIGNAL_PERM_MASK` defines send/receive bits for signal checks. `AA_USERNS_CREATE` is the user namespace creation permission.

## Control flow
Task allocation duplicates the current task context and increments label refs. Task free drops labels. Domain transitions update current, on-exec, hat, and previous labels through declared helpers. After exec commits, `aa_clear_task_ctx_trans()` releases temporary transition state.

## Dependencies
It relies on Linux `task_struct` and AppArmor blob offsets, labels, debug assertions, and audit data declarations from included users. The header expects label refcount helpers to be available.

## Integration points
`lsm.c` uses `task_ctx()` in task hooks, process attribute hooks, exec cleanup, ptrace, signal, rlimit, and user namespace hooks. `cred.h` includes this header for current-label replacement helpers. `ipc.c` uses `AA_SIGNAL_PERM_MASK`.

## Risks
Task context duplication must increment all label references or child tasks can hold dangling labels. Clearing transition state too early or too late can break change-hat return and on-exec semantics. Ptrace and signal bit reuse requires class-specific interpretation.

## Test/build signals
Runtime signals include correct inheritance of task transition state across fork, cleanup after exec, successful return from hats with token checks, ptrace denials, signal mediation, and user namespace creation policy checks.

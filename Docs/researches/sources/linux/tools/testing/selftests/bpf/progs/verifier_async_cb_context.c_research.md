# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_async_cb_context.c

## Purpose
This verifier file checks context restrictions for asynchronous callbacks from timers, work queues, and task work. It distinguishes non-sleepable callback contexts from contexts where sleepable setup programs are allowed.

## Important APIs and Data Structures
The file defines map values containing async primitives such as `bpf_timer`, work queue fields, and task-work state. Callback functions include `timer_cb`, `wq_cb`, and `task_work_cb`. Programs use annotations that expect timer callbacks to reject sleepable helpers while work queue and task-work cases succeed.

## Control Flow
Fentry and sleepable LSM programs initialize the async object in a map value and schedule the callback. The callback then attempts operations that prove its execution context, such as use of `bpf_copy_from_user` in the timer case or permitted async callback patterns in work queue/task-work cases.

## Dependencies
The source depends on BPF timers, work queues, task-work kfuncs/helpers, fentry and sleepable LSM program types, and verifier support for async callback context propagation.

## Integration Points
The verifier runner uses the embedded success/failure annotations. The maps provide value storage for async objects used by callbacks.

## Risks
Async callback rules are verifier-enforced and may evolve. A change in which helpers are sleepable can alter expected outcomes.

## Test/Build Signals
Expected signals are verifier rejection of timer callbacks using sleepable helpers and success for the annotated work queue and task-work programs.

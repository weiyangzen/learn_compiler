# Research: sources/linux/include/trace/events/signal.h

## Purpose
This header defines signal-generation and signal-delivery tracepoints. It lets tracing users observe when signals are produced, whether generation succeeded or failed, and which handler disposition is used at delivery time.

## Important APIs/data structures
Generated APIs are `trace_signal_generate()` and `trace_signal_deliver()`. The helper macro `TP_STORE_SIGINFO()` normalizes `SEND_SIG_NOINFO`, `SEND_SIG_PRIV`, and real `struct kernel_siginfo *` inputs into `errno` and `code` fields. The local enum defines generation results: delivered, ignored, already pending, overflow fail, and lose info.

`signal_generate` records signal number, errno/code, target task comm and PID, group/private flag, and result. `signal_deliver` records signal number, errno/code, handler address, and signal action flags from `struct k_sigaction`.

## Control flow
Signal code emits `signal_generate` when a signal is queued or attempted. Later, delivery code emits `signal_deliver` when a signal actually reaches the current task and a signal action has been selected. The header explicitly notes that generated and delivered signals do not always match one-to-one because signals can be ignored, lost, pending, or debugger-modified.

## Dependencies
The header includes `<linux/signal.h>`, `<linux/sched.h>`, and `<linux/tracepoint.h>`. It depends on `TASK_COMM_LEN`, `struct task_struct`, `struct kernel_siginfo`, and `struct k_sigaction`.

## Integration points
These tracepoints integrate with kernel signal handling, ftrace/perf/BPF, and process debugging tools. They are useful for diagnosing unexpected process termination, ignored signals, pending-signal saturation, and handler disposition changes.

## Risks
`info` can be sentinel values rather than a real pointer; all callers and changes must preserve the `TP_STORE_SIGINFO()` distinction. Handler addresses are exposed as raw values. Correlating generate and deliver events by PID/signal alone can be misleading under signal coalescing or debugger intervention.

## Test/build signals
Build signals include generated `signal:*` event metadata and successful use of signal/task types. Runtime signals include `signal_generate` records when sending signals with `kill`, `tgkill`, or kernel-generated faults, and `signal_deliver` records only when a signal reaches delivery.

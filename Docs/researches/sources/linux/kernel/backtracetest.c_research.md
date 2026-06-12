# Research: sources/linux/kernel/backtracetest.c

## Purpose
`backtracetest.c` is a simple loadable kernel module that exercises stack backtrace printing from process context, bottom-half workqueue context, and saved stacktrace APIs.

## Important APIs/Data Structures
- `backtrace_test_normal()` logs test headings and calls `dump_stack()`.
- `backtrace_test_bh_workfn()` is a workqueue callback that calls `dump_stack()`.
- `DECLARE_WORK(backtrace_bh_work, &backtrace_test_bh_workfn)` defines the bottom-half work item.
- `backtrace_test_saved()` uses `stack_trace_save()` and `stack_trace_print()` when `CONFIG_STACKTRACE` is enabled, otherwise logs a skip message.
- `backtrace_regression_test()` is the module init function; `exitf()` is the module exit function.

## Control Flow
Loading the module runs `backtrace_regression_test()`. It logs a start banner, runs the normal process-context dump, queues and flushes `backtrace_bh_work` on `system_bh_wq`, runs the saved-stack test, logs an end banner, and returns success. Unloading calls the empty `exitf()`.

## Dependencies
- Module framework: `module_init`, `module_exit`, metadata macros, and GPL module licensing.
- Stack tracing APIs from `linux/stacktrace.h`.
- Workqueue support from `linux/interrupt.h` and `system_bh_wq`.
- `CONFIG_STACKTRACE` controls saved trace behavior.

## Integration Points
- Intended for kernel self-test/regression use by inserting the module and inspecting kernel logs.
- Exercises generic stack dump and stack trace saving paths without asserting results in code.

## Risks
- It intentionally prints scary-looking stack traces; the log text says the trace is a self-test and not a bug.
- No automated pass/fail criteria are encoded beyond successful module initialization.
- The bottom-half test depends on `system_bh_wq` availability in the target kernel configuration.

## Test/Build Signals
- Builds as a module when included in a kernel/module build.
- Runtime signal is successful module load plus three expected log sections.
- With `CONFIG_STACKTRACE=n`, the saved backtrace branch should emit the skip message rather than fail.

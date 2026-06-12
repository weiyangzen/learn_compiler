# Research: sources/linux/kernel/trace/trace_selftest.c

## Purpose
`trace_selftest.c` provides boot-time and init-time selftests for the tracing subsystem. It is included by `trace.c` and verifies trace buffer integrity, dynamic ftrace filtering, recursion protection, register capture, function graph tracing, latency tracers, wakeup tracing, branch tracing, and related tracer startup paths.

## Important APIs/Data Structures
- `trace_valid_entry()`, `trace_test_buffer_cpu()`, and `trace_test_buffer()` validate trace buffer contents and entry types.
- Dynamic ftrace tests use several `ftrace_ops` callbacks and counters for filtered, global, and dynamically allocated probes.
- Recursion tests use `test_rec_probe` and `test_recsafe_probe`.
- Register capture tests use `test_regs_probe` with `FTRACE_OPS_FL_SAVE_REGS`.
- Function graph storage tests use `struct fgraph_fixture`, `store_entry()`, `store_return()`, and `store_bytes[]`.
- Public selftest entry points include `trace_selftest_startup_function()`, `trace_selftest_startup_function_graph()`, `trace_selftest_startup_irqsoff()`, `trace_selftest_startup_preemptoff()`, `trace_selftest_startup_preemptirqsoff()`, `trace_selftest_startup_nop()`, `trace_selftest_startup_wakeup()`, and `trace_selftest_startup_branch()`, depending on config.

## Control Flow
Most tests initialize a tracer, let it run briefly or trigger a controlled event, stop tracing, drain and validate the buffer, reset the tracer, and restart global tracing. Dynamic ftrace tests set filters on dedicated test functions, register multiple callbacks, call the functions, verify callback counters, add and remove dynamic callbacks, and ensure callbacks are disabled after unregistering.

Function graph tests register graph callbacks with a watchdog, verify entries appear, optionally test direct-call coexistence, and test graph per-call storage by storing typed values on entry and retrieving them on return. Latency tracer tests create controlled irq/preempt-off windows or wake a deadline kthread, then check both the live and snapshot buffers.

## Dependencies
This file depends on being included in `trace.c` so it can access tracing internals, tracer callbacks, global tracing state, and helper macros such as `DYN_FTRACE_TEST_NAME`. It uses kthreads, completions, scheduler attributes, ftrace, function graph tracing, ring buffers, trace arrays, and config-gated tracer features.

## Integration Points
Tracer definitions call these selftest functions when `CONFIG_FTRACE_SELFTEST` or related config options are enabled. `trace_selftest_dynamic.c` provides the noinline dynamic ftrace target functions used here.

## Risks
- The tests deliberately modify global ftrace filters and tracing state; cleanup paths must restore filters, unregister callbacks, and reset `ftrace_enabled`.
- Some tests depend on timing (`msleep(100)`, `udelay(100)`) and may be sensitive on slow or virtualized systems.
- Function graph watchdog stops tracing after a large threshold to recover from hangs, but failures can still disrupt boot diagnostics.
- Config gating is dense; a change can accidentally compile references to unavailable tracer APIs.
- The wakeup selftest must stop its kthread even after failures to avoid leaking a task.

## Test/Build Signals
This file is itself the selftest signal source. Kernel logs print `Testing ...` and `PASSED` or failure fragments. Build coverage depends on `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_IRQSOFF_TRACER`, `CONFIG_PREEMPT_TRACER`, `CONFIG_SCHED_TRACER`, `CONFIG_BRANCH_TRACER`, and related ftrace options.

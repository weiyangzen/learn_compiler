# Research: sources/linux/kernel/trace/trace_sched_wakeup.c

## Purpose
`trace_sched_wakeup.c` implements the `wakeup`, `wakeup_rt`, and `wakeup_dl` latency tracers. These tracers measure time from a task wakeup to the task being scheduled, optionally capturing function or function-graph traces during that interval.

## Important APIs/Data Structures
- Global tracer state includes `wakeup_trace`, `tracer_enabled`, `wakeup_task`, wakeup CPU/prio fields, RT/DL mode flags, `tracing_dl`, and `wakeup_lock`.
- Scheduler probes are `probe_wakeup()`, `probe_wakeup_sched_switch()`, and `probe_wakeup_migrate_task()`.
- Function tracing hooks include `wakeup_tracer_call()`, `register_wakeup_function()`, `unregister_wakeup_function()`, and graph callbacks when function graph tracing is configured.
- Three `struct tracer` instances register as `wakeup`, `wakeup_rt`, and `wakeup_dl`.

## Control Flow
- Initialization selects normal, RT, or deadline filtering, forces overwrite and latency-format flags, initializes ftrace array ops, registers sched tracepoints, resets state, and starts function tracing.
- On wakeup, the tracer filters the task by scheduling class and priority, records wakeup/sched context, captures a stack, stores the target task with a reference, and timestamps the start.
- On sched switch, if the next task is the tracked task, it records the switch, captures stack/function data, computes latency, and updates the max snapshot if the latency beats the threshold or previous maximum.
- Migration probes update the expected CPU for the tracked task.
- Reset unregisters hooks, restores trace flags, drops any tracked task reference, and clears busy state.

## Dependencies
- Depends on scheduler tracepoints, ftrace function and graph tracer APIs, deadline/RT scheduler helpers, trace buffer operations, max-latency snapshot support, stack tracing, and tracing task-info recording.
- Conditional sections depend on `CONFIG_FUNCTION_TRACER`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_FTRACE_SELFTEST`.

## Integration Points
- Registered via `core_initcall(init_wakeup_tracer)`.
- Uses `update_max_tr()` to publish maximum-latency snapshots and `trace_selftest_startup_wakeup` as the optional selftest.
- Trace option changes interact with function tracing, graph display, overwrite mode, and latency formatting.

## Risks
- Global state means only one wakeup tracer instance can be active; `wakeup_busy` enforces this.
- The task reference in `wakeup_task` must be put on every reset path.
- Memory barriers around `tracer_enabled` and `wakeup_task` are required to avoid stale task observations on other CPUs.
- Probe paths run in scheduler-sensitive contexts with IRQ/preemption constraints, so locking and tracing recursion must remain minimal.

## Test/Build Signals
- Build coverage varies with function and graph tracer configs.
- Runtime signals include successful registration of all three tracers, max-latency updates after waking tasks, correct RT/DL filtering, and passing `trace_selftest_startup_wakeup` when enabled.

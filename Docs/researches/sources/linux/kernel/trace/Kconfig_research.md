# Research: sources/linux/kernel/trace/Kconfig

## Purpose

`kernel/trace/Kconfig` defines the build-time configuration surface for Linux tracing. It declares architecture capability symbols, core tracing infrastructure, concrete tracers, dynamic event features, block IO tracing, synthetic/user events, selftests, and remote/simple ring-buffer test options.

## Important APIs/Data Structures

- Architecture capability symbols include `HAVE_FUNCTION_TRACER`, `HAVE_FUNCTION_GRAPH_TRACER`, `HAVE_DYNAMIC_FTRACE`, `HAVE_DYNAMIC_FTRACE_WITH_REGS`, `HAVE_DYNAMIC_FTRACE_WITH_ARGS`, `HAVE_SYSCALL_TRACEPOINTS`, `HAVE_RETHOOK`, and mcount-related capability flags.
- Core infrastructure symbols include `TRACING_SUPPORT`, `FTRACE`, `TRACING`, `GENERIC_TRACER`, `RING_BUFFER`, `TRACE_CLOCK`, `EVENT_TRACING`, `CONTEXT_SWITCH_TRACER`, and `RING_BUFFER_ALLOW_SWAP`.
- Main tracer options include `FUNCTION_TRACER`, `FUNCTION_GRAPH_TRACER`, `FUNCTION_PROFILER`, `STACK_TRACER`, `IRQSOFF_TRACER`, `PREEMPT_TRACER`, `SCHED_TRACER`, `HWLAT_TRACER`, `OSNOISE_TRACER`, `TIMERLAT_TRACER`, `MMIOTRACE`, `FTRACE_SYSCALLS`, `TRACER_SNAPSHOT`, and branch profiling/tracing choices.
- Dynamic event features include `FPROBE`, `FPROBE_EVENTS`, `KPROBE_EVENTS`, `UPROBE_EVENTS`, `EPROBE_EVENTS`, `PROBE_EVENTS_BTF_ARGS`, `BPF_EVENTS`, `DYNAMIC_EVENTS`, and `PROBE_EVENTS`.
- Event/data features include `SYNTH_EVENTS`, `USER_EVENTS`, `HIST_TRIGGERS`, `TRACE_EVENT_INJECT`, `TRACEPOINT_BENCHMARK`, `TRACING_MAP`, and `TRACE_EVAL_MAP_FILE`.
- Test/debug options include `FTRACE_STARTUP_TEST`, `EVENT_TRACE_STARTUP_TEST`, `RING_BUFFER_STARTUP_TEST`, `RING_BUFFER_VALIDATE_TIME_DELTAS`, `MMIOTRACE_TEST`, `PREEMPTIRQ_DELAY_TEST`, `SYNTH_EVENT_GEN_TEST`, `KPROBE_EVENT_GEN_TEST`, and `HIST_TRIGGERS_DEBUG`.
- Bottom-of-file options include `source "kernel/trace/rv/Kconfig"`, `TRACE_REMOTE`, `SIMPLE_RING_BUFFER`, and `TRACE_REMOTE_TEST`.

## Control Flow

Kconfig evaluation begins with low-level capability booleans that architectures select. `TRACING_SUPPORT` gates the visible `FTRACE` menu and depends on IRQ flags and stacktrace support.

Inside `if FTRACE`, user-visible tracer choices select shared internal symbols. Most concrete tracers select `GENERIC_TRACER`, which selects `TRACING`; `TRACING` selects ring buffer, tracepoints, event tracing, trace clock, binary printf, and Tasks RCU support.

Function tracing options layer on top of `FUNCTION_TRACER` and architecture capabilities. Dynamic ftrace variants default to yes when the base dynamic support and matching arch capabilities exist. Function graph, fprobe, and probe-event options further constrain availability through register/stack argument APIs, BTF, perf, MMU, or kprobes support.

Latency and noise tracers select snapshot and ring-buffer swap support as needed. Branch profiling uses a `choice` to select no profiling, annotated likely/unlikely profiling, or all-branch profiling, with `BRANCH_TRACER` depending on branch profiling.

Block IO tracing appears as `BLK_DEV_IO_TRACE`; it depends on SYSFS and BLOCK, and selects relay, debugfs, tracepoints, generic tracer, and stacktrace.

Selftest and benchmark options depend on the infrastructure they exercise. The file ends by including runtime verification Kconfig and declaring remote tracing/simple ring-buffer symbols and their test module.

## Dependencies

- Depends on architecture-selected capabilities for function tracing, graph tracing, dynamic patching, syscall tracepoints, register access, stack access, mcount tooling, and MMIO tracing.
- Depends on generic kernel symbols such as `STACKTRACE_SUPPORT`, `TRACE_IRQFLAGS_SUPPORT`, `KPROBES`, `PERF_EVENTS`, `BPF_SYSCALL`, `DEBUG_INFO_BTF`, `MMU`, `PCI`, `BLOCK`, `SYSFS`, `GCOV_KERNEL`, `ARCH_HAVE_NMI_SAFE_CMPXCHG`, and module support.
- Selects infrastructure implemented across `kernel/trace/`, tracepoints, ring buffer, relay/debugfs, BPF, probe, and runtime verification code.

## Integration Points

- `kernel/trace/Makefile` consumes these symbols to compile the corresponding objects.
- Trace user interfaces under tracefs/debugfs/sysfs are enabled or hidden based on these options.
- Architecture Kconfig files select the `HAVE_*` symbols to opt into generic tracing features.
- Block IO tracing in `blktrace.c` is built through `BLK_DEV_IO_TRACE` and also partly through `EVENT_TRACING` when block support is built in.
- Test modules declared here are built as modules only where their dependencies allow module builds.

## Risks

- Many options use `select`, which bypasses dependency checks on selected symbols. Incorrect selects can create impossible or bloated configurations.
- Enabling branch profiling, all-branch tracing, ring-buffer validation, GCOV profiling, or startup selftests can impose significant boot/runtime overhead.
- Function self-tracing can trace tracing code itself and add noisy or recursive-looking output.
- Some features are dangerous or specialized, such as `MMIOTRACE_TEST`, and the help text warns against casual use.
- Architecture capability symbols must accurately describe low-level ftrace and register behavior; over-selecting them can break runtime patching or event argument capture.

## Test/Build Signals

- Kconfig dependency resolution is the primary build signal: invalid combinations should be hidden or rejected.
- `FTRACE_STARTUP_TEST`, `EVENT_TRACE_STARTUP_TEST`, `RING_BUFFER_STARTUP_TEST`, `RING_BUFFER_VALIDATE_TIME_DELTAS`, and `FTRACE_SORT_STARTUP_TEST` provide boot-time validation paths.
- Module test options for preempt/IRQ delay, synthetic events, kprobe events, mmiotrace, and remote tracing exercise specific subsystems.
- `GCOV_PROFILE_FTRACE` enables coverage signals for the ftrace subsystem at a known performance cost.

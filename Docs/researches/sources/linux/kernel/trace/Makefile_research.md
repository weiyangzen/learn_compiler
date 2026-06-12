# Research: sources/linux/kernel/trace/Makefile

## Purpose

`kernel/trace/Makefile` maps trace-related Kconfig symbols to object files and applies tracing-specific compiler, sanitizer, coverage, and validation rules. It keeps the tracer implementation from being recursively instrumented while allowing selected self-test or debugging files to opt back into instrumentation.

## Important APIs/Data Structures

- `ccflags-remove-$(CONFIG_FUNCTION_TRACER) += $(CC_FLAGS_FTRACE)` removes function-tracing instrumentation from the trace subsystem by default.
- Conditional `CFLAGS_*.o` assignments opt specific objects back into ftrace instrumentation for selftests or `CONFIG_FUNCTION_SELF_TRACING`.
- `KCSAN_SANITIZE := n` disables KCSAN instrumentation under `CONFIG_FUNCTION_TRACER` to avoid recursion.
- `KBUILD_CFLAGS += -DDISABLE_BRANCH_PROFILING` prevents tracing code from being branch-profiled when branch tracing is enabled.
- `GCOV_PROFILE := y` enables GCOV when `CONFIG_GCOV_PROFILE_FTRACE` is selected.
- `obj-$(CONFIG_...) += ...` lines bind tracing symbols to objects such as `trace.o`, `ring_buffer.o`, `ftrace.o`, `blktrace.o`, probe event files, latency tracers, and test modules.
- `UNDEFINED_ALLOWLIST`, `cmd_check_undefined`, and `%.o.checked` validate that `simple_ring_buffer.o` does not pull forbidden undefined symbols.
- `libftrace-y := ftrace.o` builds ftrace support as a library object when selected.

## Control Flow

Kbuild first strips function tracing flags from the tracer itself when function tracing is enabled. If ftrace selftests or self-tracing are enabled, individual objects regain `$(CC_FLAGS_FTRACE)` so the requested trace paths can be exercised.

The object list is then assembled from Kconfig symbols. Core objects are built for `TRACING`, `RING_BUFFER`, `FUNCTION_TRACER`, `EVENT_TRACING`, and related options. Specialized tracers, dynamic event implementations, BPF trace support, boot tracing, remote tracing, and test modules are added only when their symbols are enabled.

For block tracing, `blktrace.o` is built directly for `CONFIG_BLK_DEV_IO_TRACE`; additionally, when `CONFIG_BLOCK=y`, `CONFIG_EVENT_TRACING` also pulls in `blktrace.o` so block trace event formatting support is available.

Near the end, the Makefile defines a validation rule for `simple_ring_buffer.o`. It builds `undefsyms_base.o`, computes an allowlist of compiler/tooling undefined symbols, runs `nm -u` on the simple ring buffer object, and fails the build if unexpected undefined symbols remain. The `.checked` target is added to `always-$(CONFIG_SIMPLE_RING_BUFFER)`.

## Dependencies

- Consumes Kconfig symbols defined in `kernel/trace/Kconfig` and elsewhere, including `CONFIG_FUNCTION_TRACER`, `CONFIG_TRACING`, `CONFIG_EVENT_TRACING`, `CONFIG_BLOCK`, `CONFIG_PERF_EVENTS`, `CONFIG_PM`, `CONFIG_SIMPLE_RING_BUFFER`, and many tracer-specific options.
- Relies on Kbuild variables and tools such as `$(CC_FLAGS_FTRACE)`, `$(NM)`, `$(src)`, `$(obj)`, `if_changed`, `FORCE`, sanitizer flags, and per-object CFLAGS conventions.
- Includes local trace headers by adding `-I$(src)` for `bpf_trace.o`, `trace_benchmark.o`, and `trace_events_filter.o`.

## Integration Points

- Controls which implementation files in `kernel/trace/` are compiled into vmlinux or modules.
- Mirrors the user-visible configuration in `Kconfig`; adding a new trace feature usually requires updates to both files.
- Protects runtime tracing from self-recursion by managing compiler instrumentation flags.
- Integrates pKVM-oriented simple ring-buffer validation into the normal build graph.
- Includes the `rv/` subdirectory when `CONFIG_RV` is enabled.

## Risks

- Accidentally compiling core trace objects with ftrace instrumentation can cause recursion or unstable tracing behavior.
- Missing an `obj-$(CONFIG_...)` entry leaves a Kconfig option with no implementation; stale entries can build code with unmet dependencies.
- `blktrace.o` has two inclusion paths, so changes must avoid duplicate-object or missing-symbol assumptions across `BLK_DEV_IO_TRACE`, `EVENT_TRACING`, and `BLOCK`.
- The simple ring-buffer undefined-symbol allowlist must remain tight enough to catch forbidden dependencies but broad enough for compiler-generated symbols.
- Per-object sanitizer or coverage exceptions can hide bugs if applied too broadly.

## Test/Build Signals

- `make kernel/trace/` or full kernel builds with representative configs validate object selection.
- `CONFIG_FTRACE_SELFTEST`, `CONFIG_FTRACE_STARTUP_TEST`, and `CONFIG_FUNCTION_SELF_TRACING` exercise instrumentation opt-in paths.
- `CONFIG_GCOV_PROFILE_FTRACE` verifies coverage plumbing.
- `CONFIG_SIMPLE_RING_BUFFER` triggers the `simple_ring_buffer.o.checked` undefined-symbol validation.
- Build failures from `cmd_check_undefined` are intentional signals that simple ring buffer gained disallowed dependencies.

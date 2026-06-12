# Research: sources/gcc/libsanitizer/include/sanitizer/memprof_interface.h

## Purpose
This header publishes the user-facing API for MemProf, the memory profiler runtime in libsanitizer. Its purpose is to let instrumented or manually integrated code record memory accesses, react to profiler-detected errors, control profile dumping, and provide default runtime options.

## Important APIs/Data Structures
The APIs divide cleanly into instrumentation, diagnostics, and profile lifecycle:

- Instrumentation helpers: `__memprof_record_access_range(void const volatile *addr, size_t size)` and `__memprof_record_access(void const volatile *addr)` explicitly tell the runtime that previously allocated memory was accessed.
- Error/report hooks: `__memprof_on_error()` is a user-provided callback point, and `__memprof_print_accumulated_stats()` emits collected statistics to `stderr`.
- Configuration: `__memprof_default_options()` lets a program supply a default option string if it does not rely on the LLVM runtime-default-options flag.
- Profile lifecycle control: `__memprof_profile_dump()` flushes the current memory profile and returns `0` on success, while `__memprof_profile_reset()` closes and resets the current profile output state so profiling can start again in another round.

This header defines no structs or classes. The interface is intentionally procedural and C-compatible.

## Control Flow
The expected control flow is runtime-oriented:
1. Program execution or manual integration records access events through the `record_access` APIs.
2. If MemProf detects an error, it may invoke the user-supplied `__memprof_on_error()` immediately.
3. Consumers can inspect current state with `__memprof_print_accumulated_stats()`.
4. A profile can be flushed with `__memprof_profile_dump()`.
5. If another profiling round is needed in the same process, `__memprof_profile_reset()` clears the file-descriptor state so the next dump reopens the configured output target.

The header itself contains no branching or bookkeeping; all state transitions are implemented inside the MemProf runtime.

## Dependencies
The only direct include is `<sanitizer/common_interface_defs.h>`, which provides shared ABI definitions and type support. Operationally, the header depends on the MemProf runtime to implement the declared functions and to honor the callback/configuration symbols when a program defines them.

## Integration Points
This interface is designed for integration with:
- Instrumented binaries that want to expose debugger-friendly or test-friendly control points for dumping or resetting profiles.
- Custom runtimes or allocators that need to record memory accesses explicitly.
- Crash-prone programs that want an immediate callback via `__memprof_on_error()` before a later crash can suppress the final report.
- Build or launch configurations that want binary-local default MemProf options without external environment setup.

The use of `volatile` in the access-recording pointer types suggests these entry points are meant to observe actual memory-use sites without being optimized away in normal instrumentation scenarios.

## Risks
The biggest integration risk is semantic misuse of the access-recording APIs. The header states the referenced memory must already be allocated by the program; using these calls on invalid or stale addresses can produce meaningless profiler data or runtime failures.

Profile lifecycle calls also have operational risk. Repeated dumps without understanding output-file semantics, or resets issued at the wrong time, can fragment or overwrite intended profiling sessions. The error callback is another risk point: because it may run immediately when an error is detected, callback code must be minimal and robust in compromised runtime states.

## Test/Build Signals
This is a thin public header with `extern "C"` support and no inline implementation, so the main build signal is successful linking against the MemProf runtime. Useful test signals include:
- `__memprof_profile_dump()` returning `0` on a successful dump path.
- `__memprof_profile_reset()` enabling multiple dump rounds in one process.
- `__memprof_default_options()` being honored when provided by user code.
- `__memprof_on_error()` being invoked in error-reporting scenarios.

Because the header has no local logic beyond declarations, meaningful validation is integration-based rather than unit-based.

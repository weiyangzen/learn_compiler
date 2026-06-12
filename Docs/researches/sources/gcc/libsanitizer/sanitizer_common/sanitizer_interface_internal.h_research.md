# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_interface_internal.h

## Purpose
This header declares the internal sanitizer runtime ABI that instrumented programs and sanitizer support code call into at runtime.

## Important APIs/Data Structures
- Report routing API: `__sanitizer_set_report_path`, `__sanitizer_set_report_fd`, `__sanitizer_get_report_path`
- Sandbox coordination: `__sanitizer_sandbox_arguments`, `__sanitizer_sandbox_on_notify`
- Reporting hook: `__sanitizer_report_error_summary`
- TLS and crash-state helpers: `__sanitizer_get_dtls_size`, `__sanitizer_acquire_crash_state`
- Container annotation and verification APIs
- Coverage dumping and sanitizer-coverage tracing hooks such as `__sanitizer_cov_dump`, `__sanitizer_cov_trace_cmp*`, `__sanitizer_cov_trace_pc_guard*`, and related initializers

## Control Flow
The file itself is declarative. At runtime, instrumented code calls these exported C symbols, and sanitizer runtimes are expected to provide concrete implementations or weak defaults.

## Dependencies
- `sanitizer_internal_defs.h` for exported attributes and integer typedefs

## Integration Points
This is the bridge between compiler instrumentation and runtime libraries. Coverage, container annotations, crash serialization, and report redirection all converge through this header.

## Risks
- ABI drift here is high impact because the compiler-generated calls and runtime implementation must stay aligned.
- Many symbols are weak hooks; behavior can legitimately vary depending on which runtime or client overrides are linked.

## Test/Build Signals
- `SANITIZER_INTERFACE_ATTRIBUTE` and `SANITIZER_WEAK_ATTRIBUTE` mark which functions are hard ABI entry points versus optional hooks.
- The concentration of exported coverage symbols is a clear build signal that sanitizer coverage instrumentation depends directly on this contract.

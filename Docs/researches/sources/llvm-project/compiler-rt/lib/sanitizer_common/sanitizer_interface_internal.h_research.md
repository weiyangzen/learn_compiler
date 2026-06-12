# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_interface_internal.h

## Purpose
`sanitizer_interface_internal.h` declares the C ABI between instrumented code, sanitizer runtime internals, and weak client-overridable hooks. It is the internal counterpart to public sanitizer interface definitions.

## Important APIs/Data Structures
Report APIs include `__sanitizer_set_report_path`, `__sanitizer_set_report_fd`, and `__sanitizer_get_report_path`. `__sanitizer_sandbox_arguments` carries coverage sandbox settings. The header also declares sandbox notification, report summary hooks, DTLS sizing, coverage dump/trace APIs, crash-state acquisition, contiguous-container annotation and verification APIs, module-offset lookup, and many weak sanitizer coverage callbacks.

## Control Flow
There is no implementation flow. The declarations define symbol visibility and weak linkage contracts through `SANITIZER_INTERFACE_ATTRIBUTE` and `SANITIZER_WEAK_ATTRIBUTE`.

## Dependencies
It includes `sanitizer_internal_defs.h` for integer types and visibility macros. It is wrapped in `extern "C"` to stabilize ABI names for instrumented code.

## Integration Points
Runtime source files implement these symbols, compiler instrumentation emits calls to coverage and container APIs, and user/client code can override weak hooks such as report summaries or coverage trace callbacks.

## Risks
The ABI surface is broad and externally visible; signature changes can break compiler-generated instrumentation or user code. Weak symbol behavior differs by platform and must align with `sanitizer_internal_defs.h` support macros.

## Test/Build Signals
Link tests should verify required symbols are provided by runtimes. Instrumentation tests should exercise coverage callbacks, container annotations, crash-state acquisition, report redirection, and weak hook override behavior.

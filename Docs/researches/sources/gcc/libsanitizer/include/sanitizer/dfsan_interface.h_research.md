# Research: sources/gcc/libsanitizer/include/sanitizer/dfsan_interface.h

## Purpose
Defines the public DataFlowSanitizer API for taint-label manipulation, origin tracking, signal-safe callback collection, weak interceptor hooks, and trace rendering.

## Important APIs/data structures
Core types are `dfsan_label` and `dfsan_origin`. Callback typedefs cover writes, tainted conditionals, and taint reaching functions. Label operations include `dfsan_union`, `dfsan_set_label`, `dfsan_add_label`, `dfsan_get_label`, `dfsan_get_origin`, `dfsan_read_label`, `dfsan_read_origin_of_first_taint`, `dfsan_has_label`, and `dfsan_flush`. Callback registration is done via `dfsan_set_write_callback`, `dfsan_set_conditional_callback`, and `dfsan_set_reaches_function_callback`, with paired getters for labels observed in signal handlers. Reporting helpers print or sprint origin traces and stack traces. There are also weak hooks for `memcmp` and `strncmp`, plus the C++ template overload `dfsan_set_label(label, T&)`.

## Control flow
This header is declarative, but the intended workflow is clear: callers create or combine labels, attach them to memory, propagate them through instrumented execution, and later query labels or origins. Optional callbacks observe writes or tainted control flow when DFSan was built with the relevant instrumentation flags. Trace printing APIs convert label/origin provenance into debugger- or log-friendly text.

## Dependencies
Depends on `sanitizer/common_interface_defs.h`, `<stddef.h>`, and `<stdint.h>`. It avoids exposing DFSan internal graph/node structures publicly.

## Integration points
This file is the main contract between DFSan-instrumented code and the runtime. Fuzzers and research tooling can integrate through the weak hooks and callbacks, while debugging tools can consume origin-trace strings without linking against DFSan internals.

## Risks
The comments note concurrency caveats around `dfsan_flush`, and callback behavior depends on specific compile flags being enabled. Labels are only 8 bits, so union saturation and label-space management are inherent design constraints. Signal-handler support is intentionally degraded to bitwise OR accumulation, not full callback execution.

## Test/build signals
Strong build signals are the presence of the callback typedefs and the template convenience overload for C++ callers. Because much of the behavior depends on compiler instrumentation flags, integration tests need to cover both callback-enabled and callback-disabled builds.

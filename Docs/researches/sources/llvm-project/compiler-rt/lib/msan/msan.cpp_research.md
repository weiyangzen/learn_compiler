# Research: sources/llvm-project/compiler-rt/lib/msan/msan.cpp

## Purpose
Implements the central MemorySanitizer runtime: initialization, flag parsing, TLS shadow/origin state, warning/report entry points, origin chaining, public/private interface functions, unaligned access helpers, and fiber-switch hooks.

## Important APIs/Data Structures
Exports TLS arrays `__msan_param_tls`, `__msan_param_origin_tls`, `__msan_retval_tls`, `__msan_retval_origin_tls`, vararg TLS, and `__msan_origin_tls`. Key APIs include `__msan_init`, `__msan_warning*`, `__msan_maybe_warning_*`, `__msan_maybe_store_origin_*`, `__msan_test_shadow`, `__msan_check_mem_is_initialized`, origin setters/getters, `__sanitizer_unaligned_load/store*`, and fiber switch functions. Internal state includes `Flags msan_flags`, `msan_inited`, `msan_init_is_running`, and stack-origin descriptor arrays.

## Control Flow
`__msan_init` guards against reentry, sets tool name, initializes flags, platform mapping, interceptors, fork/exit/signal handlers, shadow/origin memory, symbolizer hooks, coverage, TSD, allocator, and the main `MsanThread`. Warning entry points inspect shadow/origin values, report UMRs, and optionally halt. Origin APIs create stack, heap, and chained origins. Interface helpers clear or copy TLS state, query shadow memory, and manage fiber stack transitions.

## Dependencies
Depends on MSan origin, poisoning, reporting, thread, chained-origin depot, sanitizer_common flags/symbolizer/stackdepot/stacktrace/procmaps, and optional UBSan plugin initialization.

## Integration Points
Compiler instrumentation calls the exported `__msan_*` and `__sanitizer_unaligned_*` functions. Interceptors and allocator call into flag, origin, report, and poisoning helpers. Platform code provides shadow initialization and TSD.

## Risks
TLS ABI sizes must match compiler instrumentation expectations. Initialization order is delicate: interceptors, shadow mapping, TSD, allocator, and main thread setup are interdependent. Origin history bounds must prevent depot overuse and stack-depot use-count overflow.

## Test/Build Signals
Covered by MSan unit/integration tests built in `lib/msan/tests`, plus compiler instrumentation tests outside this file. Initialization failures produce fatal diagnostics for PIE/ASLR/shadow mapping issues.

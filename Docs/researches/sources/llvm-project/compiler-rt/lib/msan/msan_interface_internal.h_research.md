# Research: sources/llvm-project/compiler-rt/lib/msan/msan_interface_internal.h

## Purpose
Declares the private C ABI between compiler instrumentation, MSan runtime implementation, tests, and sanitizer helper code.

## Important APIs/Data Structures
The extern "C" API includes initialization, warning/report entry points, maybe-warning and maybe-store-origin variants, shadow poisoning/unpoisoning, memory intrinsic wrappers, shadow testing, origin setters/getters/chaining, alloca origin helpers, expectation/testing hooks, custom allocation/destructor callbacks, unaligned load/store helpers, death callback, shadow copy, interceptor-scope controls, and fiber switching hooks. It imports sanitizer integer/pointer typedefs into the C interface scope.

## Control Flow
The header does not implement behavior, but it defines which functions compiler-generated code may call at runtime. Functions are marked with `SANITIZER_INTERFACE_ATTRIBUTE`, and noreturn warning variants are annotated for compiler control-flow expectations.

## Dependencies
Depends on sanitizer internal definitions. Implementations are spread across `msan.cpp`, `msan_interceptors.cpp`, allocator/poisoning code, and thread code.

## Integration Points
Compiler MSan instrumentation must match these symbol names and signatures. Tests and shared objects such as `msan_loadable.cpp` include this header for runtime access. Common sanitizer code calls the unaligned and death-callback functions.

## Risks
ABI drift here can break prebuilt instrumented objects or older Clang-generated calls. Comments note compatibility functions such as `__msan_set_alloca_origin4`. Parameter TLS assumptions and noreturn annotations must remain consistent with instrumentation.

## Test/Build Signals
Build failures catch signature mismatches within compiler-rt. Runtime ABI coverage comes from MSan instrumented tests and loadable module tests that link against these symbols.

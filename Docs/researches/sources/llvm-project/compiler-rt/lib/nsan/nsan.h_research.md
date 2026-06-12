# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan.h

## Purpose
This private NSan header declares runtime entry points, shadow address helpers, floating-point metadata, ULP-difference helpers, and initialization state shared by NSan runtime components and interceptors.

## Important APIs/Data Structures
Extern "C" APIs include `__nsan_init`, `__nsan_set_value_unknown`, `__nsan_copy_values`, and weak `__nsan_default_options`. Namespace APIs include `InitializeInterceptors`, `InitializeMallocInterceptors`, `GetShadowAddrFor`, and `GetShadowTypeAddrFor`.

The central template data structure is `FTInfo<T>`, specialized for `float`, `double`, `long double`, and `__float128`. It records original/shadow types, bit types, mantissa/exponent metadata, value type IDs, type-byte patterns, C++ display names, and epsilon constants. `GET_FATAL_STACK_TRACE_IF_EMPTY` is a runtime reporting helper macro.

## Control Flow
Inline helpers map application addresses into shadow memory and shadow type memory using platform mapping constants. `GetULPDiff` compares floating-point values by bit representation, handling equal values and sign differences; `long double` has a special implementation through `__uint128_t`.

## Dependencies
The header depends on sanitizer internal definitions, `nsan_platform.h`, C math/float/limit headers, and sanitizer stack/reporting symbols used through included runtime files.

## Integration Points
Instrumentation-generated calls and interceptors rely on this header for shadow mapping and value type semantics. `nsan.cpp`, allocator files, interceptors, thread code, and tests include it to share the same type encoding contract.

## Risks
The shadow address formulas and type patterns are ABI-level runtime contracts; any mismatch with the instrumentation pass or `nsan_platform.h` corrupts shadow tracking. `long double` ULP handling is explicitly marked incomplete because 80-bit representation does not map cleanly onto the assumed sign-bit layout.

## Test/Build Signals
Compilation catches missing type metadata and address helper declarations. `NSanUnitTest.cpp` directly tests `GetULPDiff` for `float`, `double`, and `__float128`.

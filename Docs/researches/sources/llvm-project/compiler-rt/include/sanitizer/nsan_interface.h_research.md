# Research: sources/llvm-project/compiler-rt/include/sanitizer/nsan_interface.h

## Purpose

`nsan_interface.h` exposes NumericalSanitizer's public C ABI for default options, shadow-memory inspection, explicit value dumping, and explicit value checking.

## Important APIs/Data Structures

The interface declares `__nsan_default_options()`, `__nsan_dump_shadow_mem()`, `__nsan_dump_float()`, `__nsan_dump_double()`, `__nsan_dump_longdouble()`, `__nsan_check_float()`, `__nsan_check_double()`, and `__nsan_check_longdouble()`. There are no public structs; the API is a set of `extern "C"` entry points using `size_t` from `sanitizer/common_interface_defs.h`.

## Control Flow

Users may provide `__nsan_default_options()` for runtime option defaults. Instrumented or manually written code can call `__nsan_dump_shadow_mem()` with an application address range to print shadow type/value layout, or call the dump/check helpers for scalar floating-point values.

## Dependencies

The header depends on `sanitizer/common_interface_defs.h` for sanitizer ABI definitions and C/C++ linkage handling through `extern "C"`.

## Integration Points

Compiler instrumentation and users of the NSan runtime link against these symbols. The `reserved` argument to `__nsan_dump_shadow_mem()` is documented as supplied by instrumentation, making the ABI part of the compiler/runtime contract.

## Risks

The shadow dump format is diagnostic text, not a stable structured format. The scalar helpers cover only `float`, `double`, and `long double`; vector support is explicitly absent. User-provided default options must remain valid for the runtime option parser.

## Test/Build Signals

Build signals are successful inclusion from C and C++ code and symbol resolution against the NSan runtime. Runtime signals include option defaults being honored, shadow dumps showing expected type bytes, and explicit checks reporting or accepting values according to NSan policy.

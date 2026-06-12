# Research: sources/gcc/libstdc++-v3/libsupc++/atexit_arm.cc

## Purpose
This source file provides the ARM EABI compatibility entry point `__aeabi_atexit`, forwarding destructor registration to the Itanium-style C++ ABI implementation.

## Important APIs/data structures
- Includes `<cxxabi.h>`.
- Under `defined(__arm__) && defined(__ARM_EABI__)`, defines `extern "C" int __aeabi_atexit(void* object, void (*destructor)(void*), void* dso_handle) throw()` inside namespace `__aeabiv1`.

## Control flow
- When the ARM EABI preprocessor condition is true, the function immediately returns `abi::__cxa_atexit(destructor, object, dso_handle)`.
- When the condition is false, the file contributes no symbols.

## Dependencies
- `cxxabi.h` for `abi::__cxa_atexit`.
- ARM EABI compile-time macros.
- `libsupc++` destructor-registration runtime.

## Integration points
- Bridges ARM EABI runtime expectations to the library’s existing `__cxa_atexit` implementation.
- Included in the `libsupc++` source list so ARM-target builds get the compatibility symbol.

## Risks
- Target-conditional symbol emission means cross-target builds must configure macros correctly.
- ABI mismatches between ARM EABI expectations and `__cxa_atexit` semantics would affect static destruction behavior.

## Test/build signals
- The strongest signal is target-specific link success on ARM EABI builds.
- Functional runtime validation would involve registration and execution of global/static destructors on ARM targets.

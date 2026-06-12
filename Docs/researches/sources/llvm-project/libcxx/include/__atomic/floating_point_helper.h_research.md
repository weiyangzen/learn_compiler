# Research: sources/llvm-project/libcxx/include/__atomic/floating_point_helper.h

## Purpose
Provides helper predicates for floating-point atomic read-modify-write support, especially around long double formats that compiler builtins cannot handle.

## Important APIs/Data Structures
Defines `__is_fp80_long_double<T>()` and `__has_rmw_builtin<T>()`. These constexpr helpers guide `atomic<float/double/long double>` and `atomic_ref` floating-point fetch operations.

## Control Flow
The helpers inspect type traits and platform/compiler macros. They return false for x86 80-bit long double cases where atomic RMW builtins are known to fail, and true for supported floating-point types.

## Dependencies
Depends on config, `is_floating_point`, and `is_same` traits.

## Integration Points
Used by `atomic.h` and `atomic_ref.h` to choose between native floating-point atomic fetch builtins and compare-exchange loop fallbacks.

## Risks
Incorrect detection can cause compile failures or suboptimal fallback paths. Long double ABI differences across targets are the most delicate case.

## Test/Build Signals
Compile tests should cover float, double, platform long double variants, Clang/GCC differences, and fallback compare-exchange paths.

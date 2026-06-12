# Research: sources/llvm-project/libc/src/__support/FPUtil/multiply_add.h

## Purpose
Defines a small `fputil::multiply_add` wrapper for `x * y + z`, using plain arithmetic by default and FMA builtins when target CPU FMA support is available outside constexpr mode.

## Important APIs/Data Structures
The file exposes overloads of `multiply_add` for generic `T`, split by whether passing by const reference is preferable, plus float and double overloads guarded by `LIBC_TARGET_CPU_HAS_FMA_FLOAT` and `LIBC_TARGET_CPU_HAS_FMA_DOUBLE`.

## Control Flow
The default templates return `x * y + z`. When FMA support is enabled and constexpr use is not requested, float and double overloads call `__builtin_elementwise_fma` if present, otherwise `__builtin_fmaf` or `__builtin_fma`.

## Dependencies
It depends on libc type traits, common/config macros, architecture and CPU feature macros, and compiler builtin availability.

## Integration Points
The wrapper is used by numeric helpers that want an FMA opportunity without including `FMA.h`, avoiding a circular dependency through generic FMA and dyadic float code.

## Risks
The FMA path changes rounding from separate multiply/add to fused semantics, which is intended for FMA but may affect algorithms that assume two roundings. Constexpr mode intentionally avoids builtins. Only float and double receive direct FMA overloads here.

## Test/Build Signals
Build matrices should include CPUs with and without FMA feature macros and constexpr builds. Tests should compare fused versus non-fused expectations for representative algorithms rather than assuming bit-identical results across feature configurations.

# Research: sources/llvm-project/libcxx/include/__cxx03/__bit/countr.h

## Purpose
`countr.h` implements internal trailing-zero counting for unsigned-like integer values.

## Important APIs/Data Structures
APIs include `__libcpp_ctz` overloads for unsigned, unsigned long, unsigned long long, and template `__countr_zero<T>`.

## Control Flow
`__countr_zero` uses `__builtin_ctzg` with a zero fallback argument when available. Otherwise it returns `digits` for zero, dispatches to builtin ctz operations for standard widths, and scans wider values in unsigned-long-long chunks.

## Dependencies
It depends on `rotate.h`, config macros, numeric limits, and compiler ctz builtins.

## Integration Points
This helper is used by bitset-oriented algorithms such as `sort.h` partitioning to find set-bit positions efficiently.

## Risks
Classic `__builtin_ctz*` is undefined for zero, making the zero guard mandatory. Wider-than-ULL logic must shift and accumulate counts without losing bits.

## Test/Build Signals
Build signals include all builtin and fallback branches compiling for supported compilers. Test signals include zero, odd values, powers of two, maximum values, and extended-width integers where enabled.

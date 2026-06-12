# Research: sources/llvm-project/libcxx/include/__cxx03/__bit/countl.h

## Purpose
`countl.h` implements internal leading-zero counting for unsigned integer types, including extended 128-bit support when available.

## Important APIs/Data Structures
APIs include overloads of `__libcpp_clz` for unsigned, unsigned long, unsigned long long, optional `__uint128_t`, and template `__countl_zero<T>`.

## Control Flow
`__countl_zero` uses `__builtin_clzg` when available. Otherwise it handles zero explicitly, dispatches to the best builtin for standard widths, and for wider types rotates/scans chunks until a nonzero chunk is found.

## Dependencies
It depends on `rotate.h`, config macros, unsigned-integer traits, numeric limits, compiler clz builtins, and optional int128 support.

## Integration Points
The helper feeds bit algorithms and sorting bitset partition logic that need fast bit-position discovery without exposing public C++20 `<bit>` names in this C++03 component.

## Risks
Classic `__builtin_clz*` is undefined for zero, so the explicit zero handling is essential. Width adjustment must subtract the padding difference when smaller types are promoted to builtin argument widths.

## Test/Build Signals
Build signals include compiler builtin availability paths and optional int128 compilation. Test signals include zero returning `digits`, powers of two returning expected leading counts, and boundary values across all unsigned widths.

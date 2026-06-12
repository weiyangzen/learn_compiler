# Research: sources/llvm-project/compiler-rt/lib/builtins/ffsti2.c

## Purpose
Implements `__ffsti2`, the find-first-set compiler builtin for 128-bit integers, returning a one-based bit position or zero.

## Important APIs/Data Structures
Exports `__ffsti2` with `COMPILER_RT_ABI`. It uses `ti_int`/`tu_int`-family typedefs and word-union helpers from `int_lib.h` to reason about fixed-width halves.

## Control Flow
The function detects zero, otherwise uses trailing-zero logic or word splitting to compute the index of the least significant set bit and adds one for the public ffs convention.

## Dependencies
Depends on `int_lib.h` and, for wider variants, on sibling compiler-rt helpers such as `__clzsi2`, `__ctzsi2`, or `__ffsdi2` by direct call or equivalent inlined logic.

## Integration Points
Used when frontend or optimizer emits `__ffsti2` for targets without a native instruction or when ABI-compatible libgcc symbols are required.

## Risks
The public API is one-based while ctz is zero-based, so off-by-one mistakes are easy. The zero case must return zero rather than the type width.

## Test/Build Signals
Build signal is a single exported `__ffsti2` symbol with no libc requirement. Tests should include zero, one, highest-bit-only, lowest-bit-only, and cross-half boundary values for 128-bit inputs.

# Research: sources/llvm-project/compiler-rt/lib/builtins/clzti2.c

## Purpose
Implements `__clzti2`, the count-leading-zeroes compiler builtin for 128-bit integers.

## Important APIs/Data Structures
Exports `__clzti2` with `COMPILER_RT_ABI`. It uses `ti_int`/`tu_int`-family typedefs and word-union helpers from `int_lib.h` to reason about fixed-width halves.

## Control Flow
The implementation splits wider values into high and low words as needed, checks whether the high word is nonzero, and delegates the word-sized count to the smaller helper or compiler primitive. The zero input convention returns the full bit width.

## Dependencies
Depends on `int_lib.h` and, for wider variants, on sibling compiler-rt helpers such as `__clzsi2`, `__ctzsi2`, or `__ffsdi2` by direct call or equivalent inlined logic.

## Integration Points
Used when frontend or optimizer emits `__clzti2` for targets without a native instruction or when ABI-compatible libgcc symbols are required.

## Risks
The zero case and high/low word selection are the sensitive parts; off-by-one errors change every power-of-two boundary. Some files hide host builtins with macros to avoid recursive lowering.

## Test/Build Signals
Build signal is a single exported `__clzti2` symbol with no libc requirement. Tests should include zero, one, highest-bit-only, lowest-bit-only, and cross-half boundary values for 128-bit inputs.

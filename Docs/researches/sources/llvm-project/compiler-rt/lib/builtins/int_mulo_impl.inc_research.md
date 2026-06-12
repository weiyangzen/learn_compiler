# Research: sources/llvm-project/compiler-rt/lib/builtins/int_mulo_impl.inc

## Purpose
Template implementation for signed multiply-with-overflow-report builtins such as `__mulosi4`, `__mulodi4`, and `__muloti4`.

## Important APIs/Data Structures
Defines static inline `__muloXi4(fixint_t a, fixint_t b, int *overflow)`. The includer supplies signed/unsigned fixed-width types.

## Control Flow
It computes the wrapped product in unsigned arithmetic, initializes `*overflow` to zero, handles minimum-integer operands specially, computes absolute values branchlessly, and compares against signed max/min division thresholds to decide whether overflow occurred.

## Dependencies
Includes `int_lib.h` for type assumptions and `CHAR_BIT`. Includers define `fixint_t`/`fixuint_t`.

## Integration Points
Included by concrete `mulosi4.c`, `mulodi4.c`, and `muloti4.c` wrappers that expose compiler ABI symbols.

## Risks
Overflow detection depends on two's-complement arithmetic and arithmetic right shift. The returned result is the low wrapped product even when overflow is set, so callers must honor the side channel.

## Test/Build Signals
Build signal is compilation of all width wrappers. Tests should compare result and overflow flag across zero/one/min/max, sign combinations, exact boundary products, and overflowing cases.

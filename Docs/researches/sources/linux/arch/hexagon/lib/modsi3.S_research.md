# Research: sources/linux/arch/hexagon/lib/modsi3.S

## Purpose
This file implements the signed 32-bit modulo helper emitted by the compiler when inline code generation is not used. It is the remainder counterpart to `divsi3.S`.

## Important APIs/Data Structures
The key exported routine is the signed modulo helper usually surfaced as `__hexagon_modsi3` via module exports. The file contains no complex types, only the arithmetic routine and local branch labels.

## Control Flow
The routine performs signed remainder calculation using assembly control flow around sign normalization, division-style iteration, and return of the remainder value. Local labels such as `1:` indicate the internal branch structure.

## Dependencies
It depends on the standard linkage header and on ABI-compatible compiler-generated calls. The symbol is tied into external visibility by `kernel/hexagon_ksyms.c`.

## Integration Points
Any kernel code requiring compiler runtime support for signed modulo resolves here, and module code may consume the exported helper as well. It logically pairs with the signed division helper in the same library set.

## Risks
Signed modulo semantics around negative operands are easy to get wrong and must match compiler expectations exactly. Assembly ABI mistakes would propagate into arbitrary callers that never explicitly mention this helper.

## Test/Build Signals
Assembly success is the build signal. Functional validation should exercise positive and negative dividend/divisor combinations to confirm remainder semantics match C expectations.

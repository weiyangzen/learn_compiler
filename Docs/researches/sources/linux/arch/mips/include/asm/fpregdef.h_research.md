# Research: sources/linux/arch/mips/include/asm/fpregdef.h

## Purpose
Definitions for the FPU register names. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
The macro surface is anchored by `fv0`, `fv0f`, `fv1`, `fv1f`, `fa0`, `fa0f`, `fa1`, `fa1f`, `ft0`, `ft0f`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `fv0`, `fv0f`, `fv1`, `fv1f`, `fa0`, `fa0f`, `fa1`, `fa1f`.

## Dependencies
Direct dependencies are `asm/sgidefs.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked.

## Test/Build Signals
The header is 99 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.

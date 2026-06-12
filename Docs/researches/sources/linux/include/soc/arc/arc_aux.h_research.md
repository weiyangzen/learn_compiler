# Research: sources/linux/include/soc/arc/arc_aux.h

## Purpose
Provides ARC auxiliary register access helpers and typed read/write macros. It lets ARC-specific code use compiler builtins when building for ARC while allowing non-ARC builds to compile stubs.

## Important APIs/Data Structures
The primary interfaces are `read_aux_reg(r)`, `write_aux_reg(r, v)`, `READ_BCR(reg, into)`, and `WRITE_AUX(reg, into)`. On ARC, reads and writes map to `__builtin_arc_lr` and `__builtin_arc_sr`; otherwise they return zero or no-op. The BCR/AUX macros copy through an unsigned temporary and intentionally fail at link time through `bogus_undefined()` if the target object size differs.

## Control Flow
Callers read a raw auxiliary register or write a value directly, or use `READ_BCR`/`WRITE_AUX` to move a register value into a bitfield structure of the same size. Non-ARC builds elide the hardware access but still compile generic code that references these helpers.

## Dependencies
Uses ARC compiler builtins under `CONFIG_ARC` and relies on Linux type definitions such as `u32` being visible to including code. It has no runtime dependencies outside the architecture auxiliary register file.

## Integration Points
Included by ARC MCIP and timer headers and by architecture code that decodes build-configuration registers. The size-checking macros support bitfield structures that mirror hardware BCR layouts.

## Risks
The macros use type punning through pointers and require exact 32-bit-size destination structures. Non-ARC stubs can hide accidental runtime use outside ARC by returning zero, so callers must not treat stub values as real hardware state. Register operands for `write_aux_reg` must satisfy ARC builtin constraints.

## Test/Build Signals
Build signals include ARC and non-ARC compilation of headers that include this file. Runtime signals on ARC are correct BCR decoding and successful auxiliary register writes; non-ARC builds should not depend on meaningful values from the stubs.

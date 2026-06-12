# Research: sources/linux/tools/arch/riscv/include/asm/fence.h

## Purpose
This header provides the primitive RISC-V fence assembly macros used by higher-level barrier definitions.

## Important APIs/Data Structures
- `RISCV_FENCE_ASM(p, s)` stringifies predecessor and successor sets into a `fence p,s` instruction line.
- `RISCV_FENCE(p, s)` emits the instruction through volatile inline assembly with a memory clobber.

## Control Flow
There is no runtime function. Macro expansion emits exactly one `fence` instruction at the call site.

## Dependencies
The header is self-contained and depends on the RISC-V assembler accepting the specified fence operand sets.

## Integration Points
`asm/barrier.h` uses this header to implement `mb()`, `rmb()`, `wmb()`, and SMP barriers.

## Risks
The macro stringifies operands directly, so callers must pass valid RISC-V fence sets. Incorrect predecessor/successor choices create subtle ordering bugs.

## Test/Build Signals
Successful assembly of all barrier macros and inspection of generated `fence` instructions are the main signals.

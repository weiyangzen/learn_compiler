# Research: sources/linux/arch/arc/kernel/disasm.c

## Purpose
Provides ARC instruction decoding helpers used by unaligned-access emulation, kprobes, and kgdb single-step logic.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The decoder fetches instruction words, distinguishes 16- versus 32-bit encodings, classifies branches and load/store forms, resolves register/immediate operands, and computes fall-through or branch targets via `disasm_next_pc()`.

## Dependencies
- Includes: <linux/types.h>, <linux/kprobes.h>, <linux/slab.h>, <linux/uaccess.h>, <asm/disasm.h>

## Integration Points
Used by `kprobes.c`, `kgdb.c`, and unaligned-access handling. The `get_reg()`/`set_reg()` helpers bridge decoded instructions with saved register state.

## Risks
Decoder mistakes feed directly into single-step and fault-emulation logic. Errors can patch the wrong instruction, resume at the wrong PC, or emulate memory accesses incorrectly.

## Test/Build Signals
Covered indirectly by kprobes, kgdb stepping, and any ARC unaligned-emulation configuration.

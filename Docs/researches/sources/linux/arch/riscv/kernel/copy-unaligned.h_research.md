# Research: sources/linux/arch/riscv/kernel/copy-unaligned.h

## Purpose
Declares the architecture-private unaligned-copy helper interfaces used by RISC-V kernel code.

## Important APIs/Data Structures
- Declares scalar helpers `__riscv_copy_words_unaligned()` and `__riscv_copy_bytes_unaligned()`.
- Under `CONFIG_RISCV_PROBE_VECTOR_UNALIGNED_ACCESS`, also declares vector-backed variants.

## Control Flow
There is no runtime logic. The header gates vector declarations by config and exposes the symbol signatures to C code.

## Dependencies
Depends only on `linux/types.h`.

## Integration Points
Pairs with `copy-unaligned.S` and with any vector implementation compiled when vector unaligned-access probing is enabled.

## Risks
- Callers must understand that the assembly helpers copy only truncated chunk sizes, not arbitrary tails.

## Test/Build Signals
- `CONFIG_RISCV_PROBE_VECTOR_UNALIGNED_ACCESS` is the key build switch controlling API surface area.

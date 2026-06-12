# Research: sources/linux/arch/riscv/kernel/vdso/flush_icache.S

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/flush_icache.S`. int __vdso_flush_icache(void *start, void *end, unsigned long flags); SYM_FUNC_START(__vdso_flush_icache) .cfi_startproc vdso_lpad #ifdef CONFIG_SMP li a7, __NR_riscv_flush_icache ecall

## Important APIs/Data Structures
The file exposes a small interface whose important surface area is mostly its symbol names, labels, and inclusion in the surrounding arch build rules.

## Control Flow
The file is mostly linear assembly or script logic with a small number of entry labels. The terminating path returns control directly to a caller, trap exit, or firmware interface after restoring the required state.

## Dependencies
Primary headers: `<linux/linkage.h>`, `<asm/unistd.h>`, `<asm/assembler.h>`.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.

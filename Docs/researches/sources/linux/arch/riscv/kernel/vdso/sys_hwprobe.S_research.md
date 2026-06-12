# Research: sources/linux/arch/riscv/kernel/vdso/sys_hwprobe.S

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/sys_hwprobe.S`. #include <linux/linkage.h> #include <asm/unistd.h> #include <asm/assembler.h> .text SYM_FUNC_START(riscv_hwprobe) .cfi_startproc vdso_lpad li a7, __NR_riscv_hwprobe ecall ret .cfi_endproc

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

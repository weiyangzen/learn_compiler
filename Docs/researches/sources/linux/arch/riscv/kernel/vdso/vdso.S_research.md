# Research: sources/linux/arch/riscv/kernel/vdso/vdso.S

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/vdso.S`.

## Important APIs/Data Structures
Assembly or script entry labels include `vdso_start`, `vdso_end`.

## Control Flow
Execution is label-driven, with entry points such as `vdso_start`, `vdso_end` steering the linear instruction sequences.

## Dependencies
Primary headers: `<linux/init.h>`, `<linux/linkage.h>`, `<asm/page.h>`.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.

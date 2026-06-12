# Research: sources/linux/arch/riscv/kernel/vdso/vdso.lds.S

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/vdso.lds.S`. Text is well-separated from actual data: there's plenty of stuff that isn't used at runtime in between.

## Important APIs/Data Structures
Assembly or script entry labels include `global`.

## Control Flow
Execution is label-driven, with entry points such as `global` steering the linear instruction sequences. The terminating path returns control directly to a caller, trap exit, or firmware interface after restoring the required state.

## Dependencies
Primary headers: `<asm/page.h>`, `<asm/vdso.h>`, `<vdso/datapage.h>`.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.

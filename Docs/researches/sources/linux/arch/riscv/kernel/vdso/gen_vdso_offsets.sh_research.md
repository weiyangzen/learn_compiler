# Research: sources/linux/arch/riscv/kernel/vdso/gen_vdso_offsets.sh

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/gen_vdso_offsets.sh`.

## Important APIs/Data Structures
The file exposes a small interface whose important surface area is mostly its symbol names, labels, and inclusion in the surrounding arch build rules.

## Control Flow
The file is mostly linear assembly or script logic with a small number of entry labels.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
The main risk is architectural drift against neighboring headers, feature bits, and calling conventions in the RISC-V arch subtree.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.

# Research: sources/linux/arch/riscv/kernel/vdso_cfi/vdso-cfi.S

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso_cfi/vdso-cfi.S`.

## Important APIs/Data Structures
The file exposes a small interface whose important surface area is mostly its symbol names, labels, and inclusion in the surrounding arch build rules.

## Control Flow
The file is mostly linear assembly or script logic with a small number of entry labels.

## Dependencies
Primary headers: `"../vdso/vdso.S"`.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.

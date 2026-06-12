# Research: sources/linux/arch/riscv/boot/dts/thead/Makefile

## Purpose
This Makefile enumerates T-Head board DTBs for RISC-V boot builds.

## Important APIs/data structures
It conditionally lists two DTBs under `CONFIG_ARCH_THEAD`: `th1520-lichee-pi-4a.dtb` and `th1520-beaglev-ahead.dtb`.

## Control flow
The DTBs become build targets only when the T-Head platform symbol is enabled.

## Dependencies
It depends on `CONFIG_ARCH_THEAD` and the corresponding DTS files.

## Integration points
This is the board-output side of the T-Head SoC enablement defined in `Kconfig.socs` and paired with T-Head errata handling in `Kconfig.errata`.

## Risks
Low complexity; the main risk is drift between file names and actual supported boards.

## Test/build signals
Expected signal: both TH1520 DTBs build successfully under T-Head configurations.

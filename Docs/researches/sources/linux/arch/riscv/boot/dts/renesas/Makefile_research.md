# Research: sources/linux/arch/riscv/boot/dts/renesas/Makefile

## Purpose
This file selects the Renesas RISC-V DTB in the boot tree.

## Important APIs/data structures
It conditionally builds `r9a07g043f01-smarc.dtb` under `CONFIG_ARCH_R9A07G043`.

## Control flow
The DTB is emitted only when the specific Renesas SoC symbol is enabled.

## Dependencies
It depends on a fine-grained SoC symbol rather than the broader `ARCH_RENESAS` umbrella, plus the corresponding DTS file.

## Integration points
This file is one of the points where SoC-specific Kconfig granularity directly affects DTB generation and can also align with errata dependencies tied to `ARCH_R9A07G043`.

## Risks
The narrow symbol dependency is both useful and risky: if defconfigs select only the umbrella platform symbol without the SoC-specific one, no DTB will be built.

## Test/build signals
The main signal is that Renesas DTB generation follows the specific SoC symbol as intended.

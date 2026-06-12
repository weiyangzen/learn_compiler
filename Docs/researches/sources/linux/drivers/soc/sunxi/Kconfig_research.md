# Research: sources/linux/drivers/soc/sunxi/Kconfig

## Purpose
This Kconfig file defines Allwinner sunXi SoC support options for MBUS DMA quirks and the SRAM controller.

## Important APIs/data structures
`SUNXI_MBUS` is a bool defaulting to `ARCH_SUNXI` and depending on `ARM || ARM64`. `SUNXI_SRAM` is a bool defaulting to `ARCH_SUNXI` and selecting `REGMAP_MMIO`.

## Control flow
Kconfig uses architecture defaults to enable both drivers on sunXi platforms. The MBUS option controls early DMA offset fixups, while the SRAM option controls the SRAM controller driver and syscon/regmap support.

## Dependencies
`SUNXI_MBUS` requires ARM-family architectures because it manipulates platform DMA configuration for Allwinner SoCs. `SUNXI_SRAM` selects `REGMAP_MMIO` because the SRAM driver exposes selected controller registers through a regmap.

## Integration points
The symbols are consumed by `sources/linux/drivers/soc/sunxi/Makefile`, which builds `sunxi_mbus.o` and `sunxi_sram.o`.

## Risks
Defaulting to `ARCH_SUNXI` means these low-level drivers are normally always present on Allwinner kernels; regressions can affect boot, DMA, display/video, or SRAM ownership. Compile-test coverage for non-sunXi architectures is not provided here.

## Test/build signals
Build Allwinner ARM and ARM64 configurations with defaults and with each symbol disabled where possible. Confirm `REGMAP_MMIO` is selected when SRAM support is enabled.

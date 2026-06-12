# Research: sources/linux/drivers/soc/litex/Kconfig

## Purpose
This Kconfig fragment defines LiteX SoC Builder driver support, especially the LiteX SoC Controller driver.

## Important APIs and Data Structures
`CONFIG_LITEX` is a boolean umbrella symbol. `CONFIG_LITEX_SOC_CONTROLLER` is a tristate option depending on `OF` and `HAS_IOMEM`, and selecting `LITEX`.

## Control Flow
Kconfig exposes the SoC Controller option and, when enabled, ensures the common LiteX symbol is set so drivers using `linux/litex.h` can depend on it.

## Dependencies
The controller requires device tree and MMIO support.

## Integration Points
The Makefile builds `litex_soc_ctrl.o` when `CONFIG_LITEX_SOC_CONTROLLER` is enabled. Other LiteX drivers can depend on `LITEX` for accessor availability.

## Risks
The SPDX tag text uses `SPDX-License_Identifier` with an underscore, which differs from standard SPDX spelling and may be flagged by license tooling even though it is a comment.

## Test and Build Signals
Configuration tests should verify `LITEX` selection and dependency gating. Build tests should compile the controller as module and built-in.

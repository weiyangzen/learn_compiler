# Research: sources/linux/drivers/net/wan/framer/Kconfig

## Purpose
`framer/Kconfig` introduces the kernel configuration menu for the generic framer subsystem and the Lantiq PEF2256 framer driver. It controls whether the generic framer framework and provider/consumer APIs are compiled and whether the PEF2256 platform driver is available.

## Important APIs and Data Structures
This file defines three configuration symbols. `FRAMER` is a tristate menu entry for the overall subsystem. `GENERIC_FRAMER` is an internal boolean selected by concrete providers. `FRAMER_PEF2256` is a tristate user-visible driver option for the Lantiq PEF2256/FALC56 framer.

The PEF2256 option declares dependencies on `OF` and `HAS_IOMEM`, and selects `GENERIC_FRAMER`, `MFD_CORE`, and `REGMAP_MMIO`. Those selections align with `pef2256.c`, which is a device-tree matched MMIO platform driver, registers a framer provider, and creates MFD child devices.

## Control Flow
There is no runtime control flow. Configuration flow starts when `FRAMER` is enabled. If `FRAMER_PEF2256` is selected, Kconfig also enables the generic framer core and support libraries needed by the driver. The nested `if FRAMER` gate prevents provider options from appearing unless the subsystem menu is active.

## Dependencies
The file depends on the broader Linux Kconfig system and symbols supplied by OF, I/O memory support, MFD core, and regmap MMIO. The options correspond to build rules in `framer/Makefile` and `framer/pef2256/Makefile`.

## Integration Points
`CONFIG_GENERIC_FRAMER` drives compilation of `framer-core.o`. `CONFIG_FRAMER_PEF2256` drives compilation of the `pef2256/` directory and the final `framer-pef2256` module. Consumers such as the QMC HDLC driver can use the framer APIs when the framework is present, while providers select `GENERIC_FRAMER` as needed.

## Risks
Because `GENERIC_FRAMER` is only selected and not user-visible, any provider that forgets to select it would fail to link against exported framer APIs. The PEF2256 help text mentions E1/T1/J1 capability, but the implementation in the listed source currently supports only E1 through the framer config path; configuration text should not overpromise runtime support without implementation backing.

## Test and Build Signals
Build signals are `CONFIG_GENERIC_FRAMER=y/m` producing `framer-core.o` and `CONFIG_FRAMER_PEF2256=m` producing a `framer-pef2256` module. Configuration tests should verify dependency gating without OF/HAS_IOMEM and confirm that selecting PEF2256 pulls in `MFD_CORE`, `REGMAP_MMIO`, and the generic framer framework.

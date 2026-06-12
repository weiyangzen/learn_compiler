# Research: sources/linux/drivers/pcmcia/Kconfig

## Purpose
This Kconfig file defines the PCMCIA/PCCard subsystem configuration surface. It controls the core PCCard support, 16-bit PCMCIA support, CardBus support, CIS loading, bridge drivers, embedded socket drivers, and helper symbols used by resource and power-switch implementations.

## Important APIs/data structures
- `menuconfig PCCARD` enables the top-level `pcmcia_core` module or built-in core.
- `config PCMCIA` enables 16-bit PCMCIA and selects `CRC32`.
- `config PCMCIA_LOAD_CIS` enables firmware-loader based CIS overrides.
- `config CARDBUS` enables 32-bit CardBus when PCI is available.
- Socket-driver symbols include `YENTA`, `PD6729`, `PCMCIA_ALCHEMY_DEVBOARD`, `PCMCIA_BCM63XX`, `OMAP_CF`, and `ELECTRA_CF`.
- Internal/helper symbols include `PCMCIA_MAX1600`, `PCMCIA_SOC_COMMON`, `PCMCIA_SA11XX_BASE`, `PCMCIA_PROBE`, and `PCCARD_NONSTATIC`.

## Control flow
The file starts with `PCCARD`; all subordinate choices are guarded by `if PCCARD`. `PCMCIA` selects base 16-bit card support. CardBus is separate and depends only on PCI, allowing 32-bit PC-card support alongside or without some 16-bit paths. Bridge and board drivers then gate on architecture, platform, and subsystem requirements. The debug and probe options are conditional helper toggles for selected platform families and ISA-like probing.

## Dependencies
Dependencies include generic kernel capabilities such as `HAS_IOMEM`, `HAS_IOPORT`, `PCI`, `ISA`, `FW_LOADER`, and architecture/platform symbols such as `BCM63XX`, `MIPS_DB1XXX`, `ARCH_OMAP16XX`, `PPC_PASEMI`, `ARCH_SA1100`, `SA1111`, and `ARCH_PXA`.

## Integration points
The symbols selected here are consumed by `drivers/pcmcia/Makefile` to build the PCMCIA core modules and socket drivers. Several options select helpers used outside this file, such as `PCCARD_NONSTATIC` for non-static resource allocation and `PCMCIA_MAX1600` for the MAX1600 power-switch library.

## Risks
Feature combinations matter: disabling `CARDBUS` causes the core to clear socket CardBus capability at runtime, and disabling `PCMCIA_LOAD_CIS` removes automatic fake-CIS firmware handling. Platform drivers have narrow architecture dependencies, so `COMPILE_TEST` coverage is limited to the symbols that explicitly permit it. The `YENTA` defaults select CardBus and non-static resources unless expert configuration changes them.

## Test/build signals
Expected build outputs are controlled by the Makefile object mappings. Useful signals include `pcmcia_core` when `PCCARD` is enabled, `pcmcia` when `PCMCIA` is enabled, `yenta_socket` when `YENTA` is selected, and platform-specific modules such as `bcm63xx_pcmcia`, `omap_cf`, `electra_cf`, `db1xxx_ss`, and `max1600`.

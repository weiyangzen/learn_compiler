# Research: sources/linux/drivers/mfd/lpc_ich.c

## Purpose
`lpc_ich.c` is the PCI MFD driver for many Intel ICH/PCH LPC bridge variants. It discovers LPC-hosted watchdog, legacy GPIO, newer pinctrl GPIO, and SPI flash controller resources, then registers the appropriate child devices.

## Important APIs/Data Structures
Static resources describe iTCO watchdog, GPIO, and Intel SPI memory/I/O ranges. `struct lpc_ich_info` entries in `lpc_chipset_info` encode chipset names, iTCO versions, GPIO versions, GPIO pinctrl info, and SPI controller type. `struct lpc_ich_priv` tracks chipset selection and saved PCI config bytes for later restore. The exported `lpc_ich_gpio_swnode` gives the GPIO child a software node.

## Control Flow
Probe allocates private state, selects config offsets based on chipset generation, and conditionally calls `lpc_ich_init_wdt()`, `lpc_ich_init_gpio()`, `lpc_ich_init_pinctrl()`, and `lpc_ich_init_spi()`. Each initializer reads PCI config space, builds resources, enables decode when needed, handles ACPI/P2SB conflicts, and adds its MFD cell. Remove unregisters children and restores saved config space.

## Dependencies
The driver depends on PCI, ACPI resource checks, MFD core, pinctrl platform expectations, `itco_wdt` platform data, and `p2sb_bar()` for hidden P2SB resources. SPI setup uses Intel SPI board info.

## Integration Points
The driver bridges PCI LPC discovery into platform devices such as `iTCO_wdt`, `gpio_ich`, `apollolake-pinctrl`, `denverton-pinctrl`, and `intel-spi`. ACPI watchdog presence suppresses iTCO registration.

## Risks
This file mutates chipset-wide static MFD cells and resources during probe, so multi-device assumptions must be treated carefully. Resource conflicts are intentionally tolerated for some GPIO groups. SPI write-protect setup depends on chipset-specific BCR access paths.

## Test/Build Signals
Compile coverage needs PCI, ACPI, MFD, watchdog, GPIO, pinctrl, and intel-spi combinations. Runtime signals include "No MFD cells added" warnings, ACPI conflict warnings, successful resource ranges, and restore of modified config bits after remove.

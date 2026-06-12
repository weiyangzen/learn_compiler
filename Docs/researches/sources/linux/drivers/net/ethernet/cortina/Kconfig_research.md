# Research: sources/linux/drivers/net/ethernet/cortina/Kconfig

## Purpose
This Kconfig file exposes the Cortina/Gemini Ethernet vendor menu and the Gemini Gigabit Ethernet driver option.

## Important APIs/Data Structures
- `NET_VENDOR_CORTINA` controls whether Cortina Ethernet device options are shown.
- `GEMINI_ETHERNET` builds the Gemini/StorLink SL351x dual Gigabit Ethernet driver as built-in or module.
- Dependencies require Open Firmware (`OF`) and MMIO support (`HAS_IOMEM`); selections pull in `PHYLIB` and `CRC32`.

## Control Flow
Kconfig conditionally presents `GEMINI_ETHERNET` only when `NET_VENDOR_CORTINA` is enabled. The selected symbol drives the Makefile object inclusion.

## Dependencies
Depends on the kernel Kconfig system and the broader Ethernet vendor menu. Runtime driver code also expects device-tree platform devices and PHY support.

## Integration Points
`CONFIG_GEMINI_ETHERNET` feeds `drivers/net/ethernet/cortina/Makefile`, which compiles `gemini.o`.

## Risks
Missing `PHYLIB` or `OF` dependencies would produce build or probe failures; this file already selects/depends on them. The vendor default `y` only shows choices and does not force driver inclusion.

## Test/Build Signals
`make menuconfig`/`oldconfig` visibility and successful builds with `CONFIG_GEMINI_ETHERNET=m/y` validate this file.

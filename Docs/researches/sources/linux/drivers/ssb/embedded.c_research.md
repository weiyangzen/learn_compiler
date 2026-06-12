# Research: sources/linux/drivers/ssb/embedded.c

## Purpose
This file provides embedded-system glue for SSB buses. It exposes bus-level watchdog and GPIO helpers and integrates SSB PCI-core or GigE bridges with platform PCI BIOS callbacks.

## Important APIs/Data Structures
Exported APIs include `ssb_watchdog_timer_set()`, `ssb_gpio_in()`, `ssb_gpio_out()`, `ssb_gpio_outen()`, `ssb_gpio_control()`, `ssb_gpio_intmask()`, and `ssb_gpio_polarity()`. Platform PCI hooks are `ssb_pcibios_plat_dev_init()` and `ssb_pcibios_map_irq()`. `ssb_watchdog_register()` creates a `bcm47xx-wdt` platform device.

## Control Flow
Watchdog setup chooses ChipCommon or EXTIF callback implementations and registers a BCM47xx watchdog platform device. GPIO helpers take the bus GPIO lock, dispatch to ChipCommon or EXTIF helpers, and return the resulting register state. PCI BIOS helpers first try PCI-core host-mode handling, then optionally scan SSB buses for registered GigE cores that can fix up resources or map IRQs.

## Dependencies
The file depends on SSB embedded configuration, platform devices, BCM47xx watchdog data structures, SSB ChipCommon/EXTIF helpers, PCI core APIs, PCI-core driver hooks, and optional GigE driver hooks.

## Integration Points
`main.c` calls `ssb_watchdog_register()` for native SSB buses during attach. Board PCI setup code can call the exported PCI BIOS helpers to make devices behind SSB PCI bridges usable. Other kernel code can use the exported GPIO and watchdog functions as legacy SSB embedded APIs.

## Risks
GPIO wrappers warn if neither ChipCommon nor EXTIF exists, so callers must not assume all SSB buses expose GPIO. PCI fixup order matters because PCI-core and GigE bridge hooks both may inspect the same PCI device. Watchdog platform registration can fail independently from SSB bus attach, leaving no watchdog despite available hardware.

## Test/Build Signals
Build with `CONFIG_SSB_EMBEDDED`; GigE paths require `CONFIG_SSB_DRIVER_GIGE`. Runtime checks include watchdog platform-device creation, GPIO locking and delegation to both ChipCommon and EXTIF, PCI resource/IRQ fixups for PCI-core host mode, GigE PCI devices, and clean behavior when no matching SSB bridge owns a PCI device.

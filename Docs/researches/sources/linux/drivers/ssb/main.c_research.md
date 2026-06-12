# Research: sources/linux/drivers/ssb/main.c

## Purpose
This file is the core of the Sonics Silicon Backplane subsystem. It registers the SSB bus type, manages bus discovery and attach queues, registers SSB devices and drivers, handles power management, and exports common clock, reset, DMA, and bus utilities.

## Important APIs/Data Structures
Global bus state is tracked through `attach_queue`, `buses`, `next_busnumber`, `buses_mutex`, and early-boot state. Important APIs include `ssb_bus_*_register()` variants for PCI, PCMCIA, SDIO, and SoC hosts, `__ssb_driver_register()`, `ssb_driver_unregister()`, `ssb_bus_suspend()`, `ssb_bus_resume()`, `ssb_device_enable()`, `ssb_device_disable()`, `ssb_dma_translation()`, `ssb_bus_powerup()`, `ssb_bus_may_powerdown()`, `ssb_commit_settings()`, `ssb_admatch_base()`, and `ssb_admatch_size()`.

## Control Flow
Host-specific registration sets bus type, host pointer, and bus ops, then calls `ssb_bus_register()`. Registration powers the bus, initializes host transports, scans cores, initializes PCI/PCMCIA, ChipCommon, EXTIF, and MIPS cores, fetches invariants, and queues the bus for attach. `ssb_modinit()` registers the SSB bus type, attaches queued buses, and starts bridge or built-in drivers. Attach powers the bus, initializes PCI core, watchdog, GPIO, powers down when possible, registers non-system SSB devices, and moves the bus to the live list.

## Dependencies
The file depends on Linux driver model bus APIs, PCI/PCMCIA/SDIO/platform support, DMA mapping, SSB scan, SPROM, host ops, ChipCommon, EXTIF, MIPS, PCI core, GPIO, and optional GigE and bridge helpers.

## Integration Points
All SSB host implementations enter through this file. SSB client drivers bind through `ssb_bustype`. Built-in SSB system cores are initialized internally and not registered as normal SSB devices, while functional cores such as 802.11 or Ethernet can become driver-model devices. Platform flash and serial flash devices are registered after MIPS flash detection.

## Risks
Early-boot queueing avoids mutex use before the bus type is ready, so ordering changes can break embedded boot. Error unwinding crosses host init, scans, power state, lists, and device registration. Powerdown behavior differs for native SSB versus host-backed buses. Device enable/disable manipulates reset, reject, busy, and initiator bits with timeouts; mistakes can cause machine checks or inaccessible cores.

## Test/Build Signals
Build with representative host combinations: PCI, PCMCIA, SDIO, SoC, embedded MIPS, GPIO, and SPROM. Runtime validation should cover bus scan/attach, early queued buses, SSB driver probe/remove/suspend/resume/shutdown, sysfs attributes and modalias uevents, device enable/disable timeouts, clock-rate calculation, DMA translation, powerup/powerdown, and module unload cleanup.

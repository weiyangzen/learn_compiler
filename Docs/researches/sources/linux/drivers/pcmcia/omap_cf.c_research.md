# Research: sources/linux/drivers/pcmcia/omap_cf.c

## Purpose
This file implements the OMAP 16xx CompactFlash controller driver. It exposes an OMAP CF slot as a static-map PCMCIA socket, manages reset and chip-select setup, and reports insertion/removal through a timer and shared IRQ handler.

## Important APIs/data structures
- `struct omap_cf_socket` embeds `struct pcmcia_socket` and stores timer state, active/present flags, platform device, CF physical base, IRQ, and a resource placeholder.
- `omap_cf_ops` implements socket init, suspend, status, set-socket, I/O map, and memory map operations.
- CF controller registers are defined at `CF_BASE`, with `CF_STATUS`, `CF_CFG`, and `CF_CONTROL`.
- `omap_cf_driver` is registered through `platform_driver_probe()` only on OMAP16xx CPUs.

## Control flow
Module init checks `cpu_is_omap16xx()` and probes the platform driver. Probe validates platform chip-select data, IRQ, and memory resource; allocates the socket; requests a shared IRQ; remaps a fixed I/O space with `pci_remap_iospace()`; reserves the CF memory region; configures OMAP pin muxes; selects the CF chip select; fills the static-map socket fields; registers the socket; and starts the polling timer. The timer compares `omap_cf_present()` against cached state and calls `pcmcia_parse_events()` on changes. Status reports present CF cards as ready, detected, powered, and 3 V. Set-socket validates Vcc 0 or 3.3 V and asserts/deasserts CF reset.

## Dependencies
The driver depends on OMAP1 SoC I/O, mux, and CPU detection APIs, platform resources, PCI I/O remapping, PCMCIA socket services, timers, IRQs, and fixed CF controller register definitions.

## Integration points
It integrates with the PCMCIA core via `pcmcia_register_socket()` and `pccard_static_ops`. It uses `dead_socket` from the core during suspend. Platform data provides the CF chip select, and the platform resource provides the CF memory base.

## Risks
The hardware is documented as suitable mainly for CompactFlash memory cards, not arbitrary I/O cards. CF controller base is hard-coded and comments mention documentation disagreement. The driver only supports Vcc 0 and 3.3 V. Removal is marked `__exit` and the driver uses `platform_driver_probe()`, so runtime unbind is not expected.

## Test/build signals
Build is controlled by `CONFIG_OMAP_CF`. Runtime signals include successful probe on OMAP16xx, `omap_cf: csN on irq M` logging, socket registration, detect events, and correct static memory/attribute/I/O mapping over the 8 KiB CF region.

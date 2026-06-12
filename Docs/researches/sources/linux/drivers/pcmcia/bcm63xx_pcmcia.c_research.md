# Research: sources/linux/drivers/pcmcia/bcm63xx_pcmcia.c

## Purpose
This file implements the Broadcom BCM63xx PCMCIA/CardBus socket controller driver. It registers a platform socket with the PCMCIA core, handles static memory and I/O mapping, polls card status, identifies inserted card type and voltage from VS/CD signals, and optionally binds through a fake Broadcom CardBus PCI bridge.

## Important APIs/data structures
- `struct bcm63xx_pcmcia_socket` is defined in the paired header and stores the `pcmcia_socket`, register mappings, platform data, timer, card type, and cached status.
- `bcm63xx_pcmcia_operations` provides `pccard_operations`: `.init`, `.suspend`, `.get_status`, `.set_socket`, `.set_io_map`, and `.set_mem_map`.
- `vscd_to_cardtype[]` maps sampled VS/CD line combinations to `CARD_PCCARD`, `CARD_CARDBUS`, and voltage capability bits.
- The optional `bcm63xx_cardbus_driver` captures a PCI CardBus bridge device before registering the platform socket driver.

## Control flow
Probe allocates the socket, validates platform memory resources and IRQ, maps controller and I/O regions, fills static-map socket fields, initializes control/timing registers, registers the socket with `pcmcia_register_socket()`, and starts the polling timer. The poll callback reads hardware status under a spinlock, compares it with `old_status` filtered by the requested CSC mask, and calls `pcmcia_parse_events()` on changes. `set_socket()` applies reset state to the control register, reversing reset polarity for detected CardBus cards, and records the requested socket state. `get_status()` returns detect, cardbus, voltage, power, and ready flags. Removal stops the timer and unmaps/releases resources.

## Dependencies
The driver depends on BCM63xx register definitions and MMIO helpers, platform resources, GPIO ready detection, Linux timers and spinlocks, PCI support when `CONFIG_CARDBUS` is enabled, and the PCMCIA socket-service API.

## Integration points
It integrates with the PCMCIA core via `pcmcia_register_socket()` and `pccard_static_ops`. It reports socket events through `pcmcia_parse_events()`. Under CardBus, the PCI probe stores `bcm63xx_cb_dev` so the socket can advertise `SS_CAP_CARDBUS` and provide `sock->cb_dev` to the core CardBus code.

## Risks
The hardware cannot truly control socket power or status interrupts, so the driver always reports `SS_POWERON` and relies on polling. Card-type detection actively drives VS lines and depends on settling delays; unsupported combinations are logged but still leave state to be handled by the core. Probe cleanup does not call `pcmcia_unregister_socket()` in remove, so correctness depends on the platform device lifecycle matching the original assumptions. CardBus behavior depends on PCI bridge discovery order.

## Test/build signals
Build is controlled by `CONFIG_PCMCIA_BCM63XX` and optional `CONFIG_CARDBUS`. Runtime signals include successful `bcm63xx_pcmcia` platform probe, socket registration, periodic detect events, correct `SS_CARDBUS`/`SS_3VCARD` reporting, CardBus bridge registration when enabled, and error logs for unsupported card types or missing resources.

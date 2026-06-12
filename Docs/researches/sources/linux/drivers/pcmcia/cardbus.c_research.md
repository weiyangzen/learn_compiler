# Research: sources/linux/drivers/pcmcia/cardbus.c

## Purpose
This file provides the PCMCIA core's low-level CardBus attach and detach helpers. It treats CardBus devices as PCI devices behind a CardBus bridge and delegates enumeration, resource sizing, assignment, and removal to the PCI core.

## Important APIs/data structures
- `cb_alloc(struct pcmcia_socket *s)` scans and activates devices under `s->cb_dev->subordinate`.
- `cb_free(struct pcmcia_socket *s)` stops and removes devices below the CardBus bridge.
- `cardbus_config_irq_and_cls()` walks a PCI bus tree, sets a shared interrupt line, and configures PCI cacheline size.
- The helpers depend on `struct pcmcia_socket` fields `cb_dev`, `functions`, `pci_irq`, and optional `tune_bridge`.

## Control flow
On CardBus insertion, the core calls `cb_alloc()`. It locks PCI rescan/removal, scans slot 0, scans subordinate bridges in two passes, sizes and assigns bridge resources, propagates the socket IRQ to all devices with interrupt pins, invokes a socket-specific bridge tuning hook when present, adds PCI devices to the device model, and unlocks. On removal, `cb_free()` validates the bridge and subordinate bus, locks PCI rescan/removal, and removes each downstream PCI device.

## Dependencies
The file depends on the PCI core, PCMCIA socket definitions, Card Information Structure headers for shared PCMCIA context, and internal PCMCIA declarations from `cs_internal.h`.

## Integration points
`cs.c` calls `cb_alloc()` when `socket_setup()` identifies a CardBus card and `cb_free()` during shutdown/resume/replacement. Socket drivers supply `cb_dev` and `pci_irq`; yenta-like drivers may supply `tune_bridge`.

## Risks
The code assumes the CardBus bridge has a valid subordinate bus and that all devices downstream share the socket IRQ. Resource assignment is global PCI-core work, so it must be serialized with `pci_lock_rescan_remove()`. Incorrect `cb_dev` or IRQ setup in a socket driver will break enumeration or interrupts.

## Test/build signals
Compiled into `pcmcia_core` when `CONFIG_CARDBUS` is enabled. Runtime signals include CardBus insertion logs from `cs.c`, downstream PCI devices appearing after `pci_bus_add_devices()`, assigned bridge resources, and removal of devices on card eject.

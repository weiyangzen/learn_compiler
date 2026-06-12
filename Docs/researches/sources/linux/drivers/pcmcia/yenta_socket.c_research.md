# Research: sources/linux/drivers/pcmcia/yenta_socket.c

## Purpose
Implements the generic PCI CardBus/Yenta-compatible bridge driver, supporting both 32-bit CardBus cards and 16-bit PCMCIA cards through a shared `pcmcia_socket`.

## Important APIs/data structures
Uses `struct yenta_socket` and register constants from `yenta_socket.h`. Defines `yenta_socket_operations`, PCI driver `yenta_cardbus_driver`, bridge resource allocation helpers, interrupt probing, socket callbacks, and a `cardbus_type` table for TI, Ricoh, Toshiba, O2Micro, and ENE overrides.

## Control flow
PCI probe validates subordinate bus, allocates socket state, enables PCI, maps CardBus registers, initializes bridge config, disables events, allocates bridge IO/memory windows, applies vendor override, requests IRQ or starts polling, probes ISA IRQ mask, fixes parent bus numbering, registers with PCMCIA core, and creates a register dump sysfs file. Socket callbacks report CardBus/16-bit status, program power/reset/interrupt routing, configure ExCA IO/memory windows, and handle suspend/init. Interrupts clear CardBus and ExCA events and forward `SS_*` changes.

## Dependencies
Depends on PCI/CardBus APIs, PCMCIA socket services, ExCA/i82365 definitions, dynamic PCMCIA resource ops, timers, IRQs, and optional vendor headers controlled by `CONFIG_YENTA_*`.

## Integration points
Registers with PCI using a broad CardBus bridge ID table. It uses `pccard_nonstatic_ops` and exposes CardBus child resources to the PCMCIA/CardBus core.

## Risks
The driver touches PCI bridge windows, subordinate bus numbers, interrupt routing, ExCA compatibility registers, and power state, so BIOS quirks can cause regressions. Fallback polling disables CardBus support for that socket. Vendor headers depend on inclusion inside this C file.

## Test/build signals
Runtime signals include "CardBus bridge found", resource allocation/reconfiguration logs, IRQ mask/PCI IRQ log, socket status log, successful `pcmcia_register_socket()`, and usable `/sys/.../yenta_registers`.

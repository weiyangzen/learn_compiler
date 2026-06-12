# Research: sources/linux/drivers/net/can/sja1000/ems_pcmcia.c

## Purpose
This file implements the EMS CPC-CARD PCMCIA SJA1000 adapter driver. It configures the PCMCIA socket, maps the card memory window, detects up to two CAN channels, and forwards shared card interrupts to the common SJA1000 interrupt handler.

## Important APIs/data structures
- `struct ems_pcmcia_card` stores channel count, PCMCIA device, per-channel netdev pointers, and mapped base address.
- `ems_pcmcia_read_reg()` and `ems_pcmcia_write_reg()` are SJA1000 register callbacks.
- `ems_pcmcia_interrupt()` loops over registered channels and calls `sja1000_interrupt()`.
- `ems_pcmcia_tbl` matches EMS CPC-Card product IDs.

## Control flow
PCMCIA probe configures IO and memory resources, requests and maps a memory window, enables the device, and calls `ems_pcmcia_add_card()`. Card add maps the memory window with `ioremap()`, checks the EMS signature, resets and maps CAN controllers, then allocates and registers each present SJA1000 channel with custom IRQ handling. After channel registration, it requests one shared card IRQ. Removal frees the IRQ, unregisters channels, unmaps CAN memory from the card, unmaps host IO memory, frees state, and disables the PCMCIA device.

## Dependencies
The file depends on PCMCIA core APIs, MMIO mapping, SocketCAN, Linux CAN headers, and `sja1000.h`.

## Integration points
The adapter uses `SJA1000_CUSTOM_IRQ_HANDLER` so the card-level ISR can fan out to all channels. It registers through `module_pcmcia_driver()` and uses common SJA1000 netdev registration helpers.

## Risks
Probe returns zero even after some PCMCIA setup failures, matching old PCMCIA probing conventions but potentially hiding errors. The delete path calls `free_irq()` unconditionally, so cleanup ordering assumes add-card reached IRQ setup or that freeing is otherwise safe in context. Hot removal is detected by checking the card signature before servicing interrupts.

## Test/build signals
Build validation uses `CONFIG_CAN_EMS_PCMCIA`. Runtime signals are signature detection, channel registration logs, shared IRQ delivery through `sja1000_interrupt()`, and clean card removal.

# Research: sources/linux/drivers/net/can/sja1000/tscan1.c

## Purpose
This file implements an ISA driver for Technologic Systems TS-CAN1 PC/104 boards. It detects board PLD registers, derives the IRQ from jumper bits, selects a usable SJA1000 I/O window, and registers the controller through the shared SJA1000 core.

## Important APIs/data structures
Constants describe PLD offsets, board ID magic values, jumper bits, PLD base address, SJA1000 candidate I/O addresses, and register-space sizes. `tscan1_read()` and `tscan1_write()` are direct port I/O accessors for the SJA1000 core. `tscan1_isa_driver` supplies probe/remove callbacks to `module_isa_driver()`.

## Control flow
Probe reserves the PLD region for the requested ISA id, validates board ID registers, maps jumper settings to IRQ 5/6/7, allocates an SJA1000 netdevice, fills clock/OCR/CDR/accessors, then iterates candidate SJA1000 I/O base addresses. For each free candidate it programs the PLD mode register to enable that address, calls `register_sja1000dev()`, and returns on success. Remove unregisters the CAN device, disables the SJA1000 I/O space in the PLD, releases both regions, and frees the netdevice.

## Dependencies
It depends on ISA driver support, port I/O, I/O region reservation, netdevice APIs, and `sja1000.h`.

## Integration points
The TS-CAN1 PLD controls where the SJA1000 appears in ISA I/O space. Once the PLD is programmed and the SJA1000 registers are reachable, all CAN behavior is delegated to the common SJA1000 core.

## Risks
The address selection loop depends on both region availability and successful SJA1000 probing; a conflicting device can make the board unusable even if the PLD is present. Invalid JP4/JP5 settings abort probe because there is no IRQ. Remove assumes probe stored a valid netdevice in driver data.

## Test/build signals
Build requires ISA and SJA1000 support. Runtime signals include successful PLD ID reads, IRQ selection from jumpers, a `TS-CAN1 at ... irq ...` netdev message, and traffic through the registered CAN interface.

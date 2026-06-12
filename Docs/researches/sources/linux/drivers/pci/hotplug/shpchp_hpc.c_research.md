# Research: sources/linux/drivers/pci/hotplug/shpchp_hpc.c

## Purpose
This file implements the SHPC hardware programming layer. It maps controller registers, issues SHPC commands, reads slot status, handles controller interrupts or polling, and initializes/releases controller hardware resources.

## Important APIs and Data Structures
Exported internal APIs include `shpc_init()`, `shpchp_release_ctlr()`, `shpchp_check_cmd_status()`, slot power/enable/disable commands, LED commands, status readers, adapter-speed readers, and bus-speed setters. It operates on `struct controller` and `struct slot` from `shpchp.h`, with local register and command constants matching the SHPC specification.

## Control Flow
`shpc_init()` discovers the SHPC register base through capability indirect reads or AMD GOLAM assumptions, enables the PCI bridge, reserves and maps MMIO, initializes locks and waitqueue, masks interrupts, sets up polling or IRQ/MSI, reads bus speed limits, and unmasks slot events. Commands flow through `shpc_write_cmd()`, which waits for the controller not busy, writes the command register, waits for completion, and checks command status. `shpc_isr()` masks global interrupts, handles command-complete wakeups, dispatches slot events to `shpchp_ctrl.c`, clears slot event bits, and unmasks interrupts.

## Dependencies
The file depends on PCI config-space access, MMIO mapping, MSI/INTx interrupt APIs, timers for polling mode, SHPC register layout from `shpchp.h`, and policy callbacks in `shpchp_ctrl.c`.

## Integration Points
`shpchp_core.c` calls `shpc_init()` during probe and `shpchp_release_ctlr()` during remove. `shpchp_ctrl.c` uses the command/status APIs to manipulate slots. The ISR calls event handlers that queue policy work.

## Risks
Register bit masks must preserve reserved-zero bits. Command serialization and completion wait behavior are central to avoiding controller desynchronization. Error cleanup in `shpc_init()` maps and reserves resources but does not release every earlier resource on every failure path, making probe failure paths important to audit. Polling mode and interrupt mode must remain behaviorally equivalent.

## Test and Build Signals
Signals include successful MMIO reservation and mapping, IRQ/MSI request or poll timer startup, valid bus-speed logs, command completion without timeout, correct event dispatch for presence/latch/button/power fault, and clean release with interrupts masked and regions unmapped.

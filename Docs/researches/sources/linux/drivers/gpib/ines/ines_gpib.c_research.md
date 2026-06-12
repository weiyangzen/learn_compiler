# Research: sources/linux/drivers/gpib/ines/ines_gpib.c

## Purpose
This file implements the INES iGPIB 72010 driver for PCI, ISA, and optional PCMCIA boards, sharing NEC7210 protocol logic and adding INES FIFO acceleration and PCI bridge handling.

## Important APIs/data structures
The file uses `struct ines_priv` with an embedded `struct nec7210_priv`. Multiple `struct gpib_interface` instances expose PCI accelerated/unaccelerated, ISA, and optional PCMCIA variants. PCI matching is described by `ines_pci_table` and a local `struct ines_pci_id` table mapping vendor/device/subsystem IDs to GPIB BAR region, register offset, and bridge type. Key routines include `ines_accel_read()`, `ines_accel_write()`, `ines_interrupt()`, `ines_common_pci_attach()`, `ines_online()`, `ines_generic_attach()`, and detach paths for PCI/ISA/PCMCIA.

## Control flow
Module init registers the PCI driver, then gpib_common interfaces for PCI and ISA, and optionally PCMCIA interfaces and the PCMCIA driver. Attach allocates private state, initializes NEC7210 I/O callbacks, finds and enables PCI devices when applicable, requests regions and IRQs, configures bridge interrupts for PLX/AMCC/Quancom/QuickLogic variants, resets the controller, and brings the board online with or without acceleration.

Unaccelerated operations mostly forward to `nec7210_*` helpers. Accelerated reads clear and enable the input FIFO, configure extend-mode last-byte handling and transfer counter behavior, release RFD holdoff, read bytes from the FIFO until count/END/clear/timeout, then clears transfer-counter enable and reports END. Accelerated writes clear/enable the output FIFO, configure output transfer counting and optional EOI-on-last-byte behavior, fill the FIFO while waiting for space, wait for drain, and report bytes written. The common interrupt path calls `nec7210_interrupt()`, reads INES ISR3/ISR4, records IFC events, reports FIFO errors, and wakes waiters for transfer-counter and FIFO watermark conditions.

## Dependencies
The driver depends on `ines.h`, `gpib_pci_ids.h`, NEC7210 helper exports, gpib_common registration/event helpers, Linux PCI APIs, I/O port APIs, IRQ APIs, and optional PCMCIA APIs behind `CONFIG_GPIB_PCMCIA`.

## Integration points
gpib_common uses interface names such as `ines_pci`, `ines_pci_unaccel`, `ines_pci_accel`, and `ines_isa`. The PCI subsystem matches supported bridge/device IDs but the probe function is a placeholder; actual board selection is performed during gpib attach using gpib_common PCI helper functions and config filters.

## Risks
The source contains duplicated text around `static struct ines_pci_id pci_ids[]` in the viewed file, which would be a compile blocker if present exactly as shown. Several error paths after resource allocation return without local cleanup. PCI detach appears to disable PLX interrupts under the `PCI_CHIP_AMCC5920` case by checking `plx_iobase`, suggesting a likely typo. Optional PCMCIA code uses global `curr_dev`, limiting multiple-card robustness. FIFO acceleration depends on exact holdoff and transfer-counter sequencing; bugs can leave RFD holdoff active or misreport bytes.

## Test/build signals
Build signals include successful `ines_gpib.o` compilation with and without `CONFIG_GPIB_PCMCIA`, and link availability of NEC7210 exports. Runtime signals include successful PCI/ISA attach, bridge interrupt enable, FIFO read/write completion wakes, correct IFC/device-clear events, and detach without leaked IRQs/regions.

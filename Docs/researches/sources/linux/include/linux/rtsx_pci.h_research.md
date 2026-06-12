# Research: sources/linux/include/linux/rtsx_pci.h

## Purpose
This header defines the Realtek PCIe card-reader controller interface, including MMIO registers, card/clock/power bit definitions, DMA command constants, controller state, chip operation hooks, and exported helper APIs.

## Important APIs/Data Structures
Important structures are `struct pcr_handle`, `struct pcr_ops`, `struct rtsx_cr_option`, `struct rtsx_hw_param`, and `struct rtsx_pcr`. `struct rtsx_pcr` stores the PCI device, MMIO mapping, reserved DMA buffers, command/SG pointers, interrupt masks, card state, locks/completions, clock/power configuration, chip-specific ops, slots, and OCP/OVP status. APIs include register/PHY read/write helpers, command batching, DMA map/unmap/transfer, ping-pong buffer access, card pull control, clock/power/voltage switching, card-existence checks, and cleanup of unfinished transfers.

## Control Flow
Drivers build host command buffers with `rtsx_pci_init_cmd()` and `rtsx_pci_add_cmd()`, submit them with `rtsx_pci_send_cmd()`, and wait for interrupt/completion state. Data movement uses PCI DMA or ping-pong buffers. Chip-specific behavior is dispatched through `pcr_ops` for PHY tuning, LED control, power, ASPM/L1SS, OCP, and clock conversion. Card-detect work updates slot state and notifies child drivers.

## Dependencies
The header depends on scheduler types, PCI APIs, DMA/scatterlist concepts, completions, workqueues, spinlocks, mutexes, MMIO accessors, and `linux/rtsx_common.h`. It is tightly coupled to Realtek register maps and chip IDs.

## Integration Points
The PCI controller core, SD/MMC child driver, and MemoryStick support use this header to share controller state and operations. It integrates with PCI power management, ASPM/LTR, card-detect interrupts, OCP/OVP handling, and SD tuning phases.

## Risks
The large register namespace contains duplicate macro definitions and typographical names in the local snapshot, such as repeated OCP glitch masks and `GLIVCH` spellings; consumers must verify intended register values. Command/DMA buffer indices (`ci`, `sgi`) must stay within reserved buffer sizes. Hardware-specific ops can be optional, so callers must check before invoking indirect hooks where implementation permits.

## Test/Build Signals
Build RTSX PCI core and child card drivers across supported chip IDs. Runtime tests should cover register read/write, PHY update, command completion timeout, DMA transfer, card insertion/removal, voltage switching, clock tuning, ASPM transitions, and OCP/OVP interrupt processing.

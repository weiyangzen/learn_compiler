# Research: sources/linux/drivers/gpib/cec/cec_gpib.c

## Purpose
This file implements the CEC PCI GPIB adapter driver. It registers a `gpib_interface` named `cec_pci`, binds a PCI probe table for vendor/device/subsystem IDs, and adapts the board-specific PCI/PLX9050 resources to the generic NEC7210 GPIB core.

## Important APIs/Data Structures
The main exported integration object is `cec_pci_interface`, whose callbacks wrap NEC7210 operations for read, write, command, controller control, EOS, addressing, poll, serial poll, T1 delay, and return-to-local. Board state lives in `struct cec_priv`, reached through `board->private_data`, and contains the embedded `nec7210_priv`, PCI device pointer, I/O bases, and IRQ state. Constants `CEC_VENDOR_ID`, `CEC_DEV_ID`, and `CEC_SUBID` identify supported PCI hardware.

## Control Flow
Module init first registers a `pci_driver`, then registers `cec_pci_interface` with the common GPIB core. Attach allocates private data, initializes the NEC7210 function pointers for I/O port access, finds a matching PCI device through `gpib_pci_get_device`, enables the device, requests PCI BAR regions, records PLX and NEC7210 I/O bases, installs the shared IRQ, allocates a pseudo IRQ, resets/initializes the NEC7210, and enables PLX interrupt routing. Interrupt handling locks `board->spinlock` and delegates to `nec7210_interrupt`. Detach unwinds pseudo IRQ, PLX interrupt enable, real IRQ, NEC reset, PCI regions, PCI refcount, and private data.

## Dependencies
The driver depends on the common GPIB registration API, NEC7210 helper functions, PCI core calls, PLX9050 register definitions, Linux IRQ/timer facilities, and kernel allocation helpers. It expects the included `cec.h` to define `struct cec_priv`, `cec_reg_offset`, and PLX register/bit constants.

## Integration Points
Users select the interface by name through the common GPIB board-type configuration path. The common layer later calls this file's attach/detach and I/O callbacks. Hardware interrupts and pseudo interrupts both flow into the same NEC7210 interrupt handler.

## Risks
Several attach failure paths return without freeing earlier allocations or PCI resources, so partial attach failures can leak private data, requested regions, or IRQs. `cec_pci_probe` is a no-op, so actual selection is deferred to attach and depends on user configuration. The driver returns `-1` for pseudo IRQ allocation failure instead of a conventional errno.

## Test/Build Signals
The file should build as a GPL kernel module with PCI support and the NEC7210/GPIB common code available. Useful validation signals are successful `pci_register_driver`, `gpib_register_driver`, board attach to a matching PLX9050-backed CEC PCI device, interrupt delivery, and clean attach/detach cycles without leaked PCI regions or IRQ warnings.

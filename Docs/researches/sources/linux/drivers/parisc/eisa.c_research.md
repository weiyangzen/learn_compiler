# Research: sources/linux/drivers/parisc/eisa.c

## Purpose
`eisa.c` is the PA-RISC EISA bus adapter driver for Mongoose and Wax bus adapters. It provides EISA port accessors, initializes the cascaded 8259-compatible interrupt controllers, maps the EISA EEPROM, invokes EEPROM-based bus enumeration, and registers an EISA root bus with the generic EISA core.

## Important APIs/Data Structures
- `eisa_in8/eisa_in16/eisa_in32` and `eisa_out8/eisa_out16/eisa_out32` implement EISA I/O port access through GSC MMIO after `eisa_permute()` translates EISA port numbers into PA-RISC physical addresses.
- `struct eisa_ba` wraps a `pci_hba_data`, EEPROM physical address, and `eisa_root_device`; this file uses one static instance because the supported adapters cannot be flexed.
- `eisa_interrupt_type` is an `irq_chip` with mask/unmask callbacks for IRQs 0-15.
- `eisa_make_irq_level()` and `eisa_make_irq_edge()` set the cached trigger-mode bitmap used by `init_eisa_pic()`.

## Control Flow
`parisc_eisa_init()` registers a PA-RISC driver for Mongoose and Wax EISA adapters. `eisa_probe()` claims bus MMIO and I/O resources, registers the adapter as a PCI HBA, requests the adapter interrupt, reserves IRQ2 as the cascade, installs simple handlers for EISA IRQs 0-15, maps the EEPROM, calls `eisa_enumerator()`, initializes the PICs, and optionally registers an `eisa_root_device`. Runtime interrupts enter `eisa_irq()`, which reads the active EISA IRQ, masks it, sends specific EOIs to master/slave PICs, dispatches `generic_handle_irq()`, then unmasks the IRQ. The `eisa_irq_edge=` boot parameter clears trigger-mode bits before PIC initialization.

## Dependencies
The file depends on PA-RISC GSC MMIO accessors, the parisc bus driver framework, generic IRQ core, EISA core types, `eisa_enumerator()` from the local EISA enumerator, `eisa_eeprom_addr` from the EEPROM interface, and CCIO helpers from `iommu.h` for resource ownership and IOMMU lookup.

## Integration Points
It exports EISA port accessor symbols when PCI is disabled, sets the global `EISA_bus` flag, fills `pci_hba_data` so generic PCI-style I/O helpers can find host resources, exposes the mapped EEPROM to `eisa_eeprom.c`, and feeds resources/IRQ polarity to `eisa_enumerator.c`. The EISA root registration lets generic EISA device discovery run above the adapter.

## Risks
The driver relies on a single global adapter and global IRQ masks, so it is not structured for multiple EISA controllers. Error unwinding does not release every earlier resource, for example the MMIO resource path is not fully symmetrical. IRQ trigger polarity is partly command-line driven and only later refined by EEPROM enumeration. The interrupt path assumes the hardware interrupt acknowledge register yields a valid 4-bit IRQ and masks/unmasks under one spinlock.

## Test/Build Signals
Build coverage comes from PA-RISC configurations with EISA and the local `CONFIG_PCI` conditional export path. Runtime signals are boot logs identifying Mongoose or Wax, successful resource claims, `EISA EEPROM at ...` from the companion misc driver, EISA slot enumeration logs, functional `/sys/bus/eisa` registration, and working ISA/EISA device interrupts including `eisa_irq_edge=` cases.

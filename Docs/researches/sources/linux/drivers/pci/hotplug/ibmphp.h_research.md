# Research: sources/linux/drivers/pci/hotplug/ibmphp.h

## Purpose

This header is the private contract for the IBM PCI hotplug driver. It defines EBDA firmware structures, resource-management structures, HPC command/status constants, bitfield conversion macros, shared globals, subsystem prototypes, and the core runtime `slot`, `controller`, and `pci_func` objects.

## Important APIs/Data Structures

- EBDA structures include `rio_table_hdr`, `scal_detail`, `rio_detail`, `opt_rio`, `ebda_hpc_list`, `ebda_hpc_slot`, `ebda_hpc_bus`, `ebda_rsrc_list`, and `ebda_pci_rsrc`.
- Controller access variants are `isa_ctlr_access`, `pci_ctlr_access`, and `wpeg_i2c_ctlr_access`.
- Resource allocator objects include `bus_info`, `range_node`, `bus_node`, `resource_node`, and `res_needed`.
- Runtime hotplug objects are `struct slot`, `struct controller`, and `struct pci_func`.
- HPC command constants cover controller IRQ/reset, slot power/attention, all-slot operations, and bus speed/mode programming.
- Status macros such as `SLOT_POWER()`, `SLOT_PRESENT()`, `SLOT_LATCH()`, `CURRENT_BUS_SPEED()`, and `CTLR_RESULT()` translate raw HPC bits to driver enums.

## Control Flow

The header has no executable flow, but it defines the data and command vocabulary used by the IBM driver. EBDA parsing code populates controller, bus, slot, and resource structures; HPC access code consumes command and read constants; resource code consumes `bus_node`/`resource_node`; and `ibmphp_core.c` uses slot/controller macros and prototypes to implement hotplug operations.

## Dependencies

- Linux PCI hotplug core for `struct hotplug_slot`.
- PCI register definitions from `<linux/pci_regs.h>`.
- Kernel list APIs through structures embedding `struct list_head`.
- x86/IBM platform firmware conventions represented by EBDA and HPC command layouts.

## Integration Points

- `ibmphp_core.c` uses the hotplug slot ops declaration, runtime structs, status macros, and HPC command constants.
- EBDA discovery, resource allocation, PCI configuration, and HPC low-level access are implemented in other IBM hotplug files through the prototypes declared here.
- The Linux PCI hotplug core receives `struct hotplug_slot` embedded in `struct slot`.

## Risks

- The header is broad and couples many subsystems; a structure or macro change can affect EBDA parsing, resource allocation, PCI configuration, and controller I/O simultaneously.
- Many constants mirror firmware bit assignments; an incorrect mask can invert latch, presence, power-good, or bus-mode semantics.
- Several macros evaluate arguments directly and assume raw status bytes have already been refreshed.
- The `MY_NAME` macro changes depending on built-in versus module configuration, which affects logging consistency.
- Comments indicate legacy assumptions and incomplete future support for higher bus speeds.

## Test/Build Signals

- Build signal: all IBM hotplug translation units must agree on this header's structure layouts and prototypes.
- Firmware signal: EBDA parser output should populate `ibmphp_slot_head`, controller lists, and bus/resource lists matching these structures.
- Runtime signal: hotplug-core status callbacks should report values consistent with the `SLOT_*` macros.
- Failure signal: wrong attention, latch, presence, or speed reporting often traces back to stale status bytes or incorrect macro interpretation from this header.

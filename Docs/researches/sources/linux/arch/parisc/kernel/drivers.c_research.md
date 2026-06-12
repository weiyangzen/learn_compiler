# Research: sources/linux/arch/parisc/kernel/drivers.c

## Purpose
Implements PA-RISC device discovery, bus registration, hardware-path translation, driver matching, and platform inventory printing.

## Important APIs/Data Structures
Notable data structures include `recurse_struct`, `match_count`, `find_data`, `match_id_data`, `parisc_device`, `parse_tree_data`, `device`. Key callable interfaces are `check_dev`, `parse_tree_node`, `descend_children`, `for_each_padev`, `match_device`, `parisc_driver_probe`, `parisc_driver_remove`, `register_parisc_driver`. Important macros/constants include `pa_dev_attr`, `pa_dev_attr_id`, `BC_PORT_MASK`, `BC_LOWER_PORT`, `BUS_CONVERTER`, `IS_LOWER_PORT`, `MAX_NATIVE_DEVICES`, `NATIVE_DEVICE_OFFSET`, `FLEX_MASK`, `IO_IO_LOW`.

## Control Flow
Initialization first registers the PA-RISC bus root, then later discovery code builds or walks the hardware tree, allocates placeholder nodes, fills them from PDC IODC data, and recursively probes lower and native buses. At runtime driver registration uses the ID tables to match devices, while helper paths translate between hardware paths, PCI topology, and `struct device` instances.

## Dependencies
Direct dependencies visible in the file include `linux/slab.h`, `linux/types.h`, `linux/kernel.h`, `linux/pci.h`, `linux/spinlock.h`, `linux/string.h`, `linux/export.h`, `linux/dma-map-ops.h`, `asm/hardware.h`, `asm/io.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This source bridges PA-RISC firmware inventory and Linux's generic driver model. It exports helpers to PA-RISC drivers, PCI code, DMA setup, QEMU machine-description dumping, and hardware-path based lookup code used elsewhere in the architecture.

## Risks
Discovery relies on firmware data, handwritten bus-walk rules, and hardware-path conventions with several documented quirks. Tree mismatches or duplicate-path handling bugs can orphan devices, misbind drivers, or misdescribe resources before higher-level drivers even run.

## Test/Build Signals
Signals include successful registration of the PA-RISC bus, sensible device inventory output, stable hardware-path translation, and correct driver matching on real hardware or QEMU inventory dumps.

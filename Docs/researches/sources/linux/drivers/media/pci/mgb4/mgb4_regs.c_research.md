# Research: sources/linux/drivers/media/pci/mgb4/mgb4_regs.c

## Purpose
`mgb4_regs.c` maps and unmaps MGB4 FPGA register resources.

## Important APIs/Data Structures
Exports are `mgb4_regs_map` and `mgb4_regs_free`. They operate on `struct resource` and `struct mgb4_regs`, which stores an ioremapped base and resource size.

## Control Flow
Map computes resource size, ioremaps the memory region, stores mapping state, and returns an error if mapping fails. Free unmaps any existing register base.

## Dependencies
It depends on Linux I/O memory mapping APIs and `mgb4_regs.h`.

## Integration Points
`mgb4_core.c` maps video and CMT register windows through this API; all other MGB4 components use the resulting `struct mgb4_regs` for MMIO access.

## Risks
Incorrect resource start/end adjustment in callers maps the wrong BAR offset. Access after free would dereference invalid MMIO.

## Test/Build Signals
Runtime signals are successful video/CMT register mapping at probe and no faults during register reads/writes or removal.

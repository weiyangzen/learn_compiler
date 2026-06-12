# Research: sources/linux/drivers/media/pci/mgb4/mgb4_regs.h

## Purpose
`mgb4_regs.h` defines the MGB4 register-map wrapper and MMIO access helpers.

## Important APIs/Data Structures
It defines `struct mgb4_regs` with base pointer and size, macros `mgb4_write_reg` and `mgb4_read_reg`, inline `mgb4_mask_reg`, and declarations for map/free helpers.

## Control Flow
Core maps register windows into `struct mgb4_regs`; all MGB4 components then use read/write/mask helpers to program FPGA video, CMT, and channel registers.

## Dependencies
It depends on Linux I/O accessors and resource mapping functions implemented in `mgb4_regs.c`.

## Integration Points
Shared by core, CMT, VIN, VOUT, sysfs, trigger, and IO helpers.

## Risks
The macros do not perform bounds checking against `regs->size`; wrong offsets can access unintended MMIO. `mgb4_mask_reg` read-modify-write is not internally locked.

## Test/Build Signals
Runtime signals include correct register values in debugfs/sysfs and stable behavior under concurrent video/sysfs operations.

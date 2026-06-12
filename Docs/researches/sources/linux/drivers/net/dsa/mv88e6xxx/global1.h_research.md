# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global1.h

## Purpose
`global1.h` defines the Global1 register map, bit fields, and local function prototypes for Global1, ATU, VTU, STU, statistics, reset, management, and PPU support.

## Important APIs/data structures
The header defines register offsets for status, MAC, VTU, ATU, priority maps, monitor control, global control, statistics operation, and statistics counters. It also declares Global1 helpers from `global1.c`, ATU functions from `global1_atu.c`, and VTU/STU functions from `global1_vtu.c`. It relies on `struct mv88e6xxx_chip`, `struct mv88e6xxx_atu_entry`, `struct mv88e6xxx_vtu_entry`, `struct mv88e6xxx_stu_entry`, and `enum mv88e6xxx_egress_direction`.

## Control flow
The header has no executable flow, but its constants encode how control-flow helpers build hardware operations: BUSY bits gate ATU/VTU/stat operations, status bits drive reset/PPU/EEPROM waits, and masks determine how per-generation fields are packed.

## Dependencies
It includes `chip.h` for shared mv88e6xxx types and uses kernel bit macros. Consumers depend on consistent register definitions when programming Global1 through `mv88e6xxx_g1_read()` and `mv88e6xxx_g1_write()`.

## Integration points
`global1.c`, `global1_atu.c`, `global1_vtu.c`, and `devlink.c` include this header. The prototypes are also consumed by setup, VLAN/FDB, statistics, devlink, and interrupt handling code elsewhere in the driver.

## Risks
Register aliases share offsets across chip generations, so incorrect use of a define can write a valid offset with the wrong semantic meaning. Masks for DB/FID/SID/VID packing are central to table correctness. Header/API changes can break multiple translation units at once.

## Test/build signals
Build signals are clean compilation of all Global1 users and no duplicate/missing declarations. Runtime signals are indirect: ATU/VTU operations, statistics, reset, RMU disablement, and monitor/CPU routing work on supported generations.

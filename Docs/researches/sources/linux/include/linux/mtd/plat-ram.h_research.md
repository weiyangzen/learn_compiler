# Research: sources/linux/include/linux/mtd/plat-ram.h

## Purpose
Defines platform data for RAM-backed MTD devices.

## Important APIs/data structures
`PLATRAM_RO` and `PLATRAM_RW` select read-only or read-write behavior. `struct platdata_mtd_ram` stores map name, bank width, bank-width shift, partition table/count, and read-only flag.

Local declaration scan: 3 macros, 2 struct declarations, 0 enum declarations. Notable declarations include structs `platdata_mtd_ram`, `mtd_partition`.

## Control flow
Platform setup passes this data to the plat-ram driver, which maps memory, initializes an MTD RAM device with the requested bank width and access mode, then registers partitions.

## Dependencies
Uses `struct mtd_partition` from MTD partition declarations supplied by consumers. Direct include scan: none.

## Integration points
Connects platform memory resources to MTD as RAM/ROM-like devices, often for board-specific memory windows or tests.

## Risks
Bank width and shift must match memory wiring. Marking mutable memory read-only or writable changes user-visible behavior and test assumptions.

## Test/build signals
Build signal is plat-ram driver compilation. Runtime signals include correct read-only enforcement, expected map name, and partition registration.

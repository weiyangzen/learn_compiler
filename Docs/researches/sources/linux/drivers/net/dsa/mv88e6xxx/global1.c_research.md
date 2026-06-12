# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global1.c

## Purpose
`global1.c` implements accessors and chip-generation helpers for Marvell Global1 registers. It covers low-level Global1 read/write/wait operations, switch reset and EEPROM readiness, switch MAC programming, PPU control, priority maps, monitor/CPU/PTP destination registers, RMU disablement, device numbering, and statistics capture/read/clear.

## Important APIs/data structures
Core accessors are `mv88e6xxx_g1_read()`, `mv88e6xxx_g1_write()`, `mv88e6xxx_g1_wait_bit()`, and `mv88e6xxx_g1_wait_mask()`. Exported operations include generation-specific reset functions, PPU enable/disable, `mv88e6xxx_g1_set_switch_mac()`, priority mapping helpers, egress/CPU/PTP CPU destination setters, RMU disable helpers, `mv88e6xxx_g1_set_device_number()`, and statistics functions such as `mv88e6xxx_g1_stats_snapshot()`, `mv88e6xxx_g1_stats_read()`, and `mv88e6xxx_g1_stats_clear()`.

## Control flow
All Global1 access uses `chip->info->global1_addr`. Reset helpers set control bits, then wait for InitReady and, where applicable, PPU polling state. EEPROM wait loops poll status until EEPROM done or timeout, with a special pre-reset path for 6250-class devices that may have missed the clear-on-read status bit. Statistics operations write an operation code with BUSY, then poll BUSY clear before reading latched counter words.

## Dependencies
The file depends on `chip.h`, `global1.h`, base MDIO helpers (`mv88e6xxx_read()`, `mv88e6xxx_write()`, `mv88e6xxx_wait_*()`), Linux bitfield helpers, Ethernet frame constants, and `chip->info` capabilities such as Global1 address and device generation.

## Integration points
Most functions are selected through `chip->info->ops` in switch setup and runtime paths. `phy.c` uses PPU enable/disable hooks indirectly. Statistics collection calls the snapshot/read/clear helpers. CPU, monitor, RMU, priority, and device-number helpers are used during chip initialization and DSA fabric configuration.

## Risks
Status bits are chip-generation specific, so using the wrong helper can wait on the wrong PPU encoding or program incompatible monitor fields. EEPROM done is clear-on-read, making ordering important after reset/reload. Stats read silently returns zero on intermediate access errors because the function is `void`. Several helpers require callers to hold the mv88e6xxx register lock; the file does not lock internally.

## Test/build signals
Build signals include successful compilation against register defines in `global1.h`. Runtime signals include reset completing without timeout, EEPROM wait success, stats counters changing after snapshot/read, PPU transitions completing, and CPU/monitor traffic routing as expected on the target chip generation.

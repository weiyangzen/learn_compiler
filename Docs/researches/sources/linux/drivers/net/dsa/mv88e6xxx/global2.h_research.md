# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global2.h

## Purpose
`global2.h` defines the Global2 register map, bit fields, indirect table constants, scratch/GPIO register identifiers, and function prototypes for Global2 support.

## Important APIs/data structures
The header defines offsets and masks for interrupt source/mask, management enables, switch management, device mapping, trunk mask/mapping, IRL, PVT, switch MAC, ATU stats, priority override, EEPROM, AVB, SMI PHY, scratch/misc, watchdog, QoS weights, and misc control. It declares Global2 helpers, EEPROM accessors, SMI PHY accessors, IRQ setup/free, AVB/watchdog/GPIO ops objects, scratch SMI mux helpers, and ATU stats functions.

## Control flow
The header has no executable flow, but its constants define how command-style operations are sequenced: UPDATE bits for table writes, BUSY bits for IRL/PVT/EEPROM/AVB/SMI operations, and pointer/data masks for indirect registers.

## Dependencies
It includes `chip.h` and uses kernel bit macros. Consumers rely on DSA, MDIO, ethtool, IRQ, AVB, GPIO, and watchdog types reachable through shared mv88e6xxx headers.

## Integration points
`global2.c`, `global2_avb.c`, `global2_scratch.c`, `devlink.c`, `hwtstamp.c`, PCS, PHY, setup, and interrupt code use this header. The extern ops declarations connect per-chip operation tables to the implementations in this source group.

## Risks
Many constants overlap by offset for different chip families; selecting the wrong register semantic can break unrelated hardware functions. SMI, AVB, EEPROM, and watchdog command encodings are especially sensitive because they combine op, pointer, port, and data fields in one register.

## Test/build signals
Build signals are clean compilation of all Global2 users and exported ops resolving. Runtime signals are indirect through Global2 features: interrupts, SMI PHY access, EEPROM, AVB/PTP, GPIO scratch access, watchdog, devlink PVT/ATU stats, and management frame routing.

# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global1_atu.c

## Purpose
`global1_atu.c` implements Address Translation Unit operations: learning controls, age timer, hash selection, get-next iteration, load/purge, flush/move/remove, and ATU violation interrupt handling.

## Important APIs/data structures
Public functions include `mv88e6xxx_g1_atu_set_learn2all()`, `mv88e6xxx_g1_atu_set_age_time()`, `mv88e6165_g1_atu_get_hash()`, `mv88e6165_g1_atu_set_hash()`, `mv88e6xxx_g1_atu_get_next()`, `mv88e6xxx_g1_atu_getnext()`, `mv88e6xxx_g1_atu_loadpurge()`, `mv88e6xxx_g1_atu_flush()`, `mv88e6xxx_g1_atu_remove()`, and ATU problem IRQ setup/free. The central data structure is `struct mv88e6xxx_atu_entry`, carrying MAC, state, trunk flag, and port vector.

## Control flow
ATU operations wait for BUSY clear, write/read MAC and data registers as needed, encode the target FID according to chip database count, write the operation register with BUSY and opcode, then wait again. Get-next writes the starting MAC only for the first invalid entry, then reads back data and MAC. Load/purge writes MAC and data before issuing LOAD_DB. Flush/remove uses the flush/move opcode family with state zero for flush and state full for move. The IRQ thread clears the violation latch, reads operation/data/MAC/FID context, traces member/miss/full violations, increments per-port counters, and invokes MAB miss handling for eligible non-standalone FIDs.

## Dependencies
The file depends on Global1 register access, `mv88e6xxx_num_databases()`, `mv88e6xxx_port_mask()`, `chip->info->age_time_coeff`, `chip->info->atu_move_port_mask`, Linux IRQ/irqdomain APIs, tracepoints, and `mv88e6xxx_handle_miss_violation()` from switchdev integration.

## Integration points
FDB, VLAN database management, devlink ATU snapshots/resources, and switchdev learning/MAB paths depend on these helpers. The ATU problem IRQ maps from the Global1 IRQ domain using `MV88E6XXX_G1_STS_IRQ_ATU_PROB` and updates `chip->ports[*].atu_*_violation` counters.

## Risks
FID packing changes with database count; errors there address the wrong ATU database. `spid = entry.state` in violation handling assumes the hardware encodes source port in the state field for violations, so bounds checks are inconsistent across violation types. ATU move/remove requires `atu_move_port_mask`; unsupported chips return `-EOPNOTSUPP`. Callers must serialize access with the register lock when required by higher-level paths.

## Test/build signals
Build signals include tracepoint and IRQ domain symbols resolving. Runtime tests should exercise FDB add/delete/flush, ATU get-next enumeration across FIDs, devlink ATU snapshots, hash get/set validation, age timer range checks, and generated ATU violation interrupts updating counters.

# Research: sources/linux/drivers/ata/pata_parport/aten.c
## Purpose
This file implements the protocol backend for the ATEN EH-100 parallel-port IDE adapter. It provides the low-level register and block-transfer sequences needed by the generic `pata_parport` core.

## Important APIs/Data Structures
The central object is the `struct pi_protocol aten` definition. Its mode-specific methods are `aten_write_regr()`, `aten_read_regr()`, `aten_read_block()`, `aten_write_block()`, `aten_connect()`, `aten_disconnect()`, and `aten_log_adapter()`, with `cont_map` providing the adapter-specific register bank translation.

## Control Flow
When the core claims a parport device, it calls `aten_connect()` to snapshot port state and place the adapter into its active mode. Subsequent ATA taskfile accesses route through the register callbacks, while PIO data paths route through the block callbacks and choose either a 4-bit or 8-bit transfer sequence based on `pi->mode`.

## Dependencies
The backend depends on `pata_parport.h` for `struct pi_protocol`, `struct pi_adapter`, and the low-level `w0/r0/w2/r1` I/O macros. It has no independent probe function, so it also depends on the core's generic protocol test path being sufficient to validate EH-100 hardware.

## Integration Points
Registration uses `module_pata_parport_driver(aten)`, which makes the protocol available to the `pata_parport` core for automatic probing or manual `new_device` attachment. The `max_mode = 2` and `epp_first = 2` fields tell the core that only the 4-bit and 8-bit paths are real for this backend.

## Risks
There is no dedicated `test_port()` or `test_proto()` callback, so discovery quality depends on the generic register-echo test from the core. The file also explicitly excludes EH-132 EPP support, meaning hardware variants that look similar but require different transfer semantics will not work through this backend.

## Test/Build Signals
The backend logs the adapter type, chosen mode, and delay at attachment time. Build integration is minimal and obvious: a successful module build plus registration through the helper macro is enough to expose the protocol to the core.

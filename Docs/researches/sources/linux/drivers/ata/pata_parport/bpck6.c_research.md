# Research: sources/linux/drivers/ata/pata_parport/bpck6.c
## Purpose
This backend supports MicroSolutions BACKPACK Series 6 drives, which use a different controller protocol than the older Series 5 hardware. It is built around the Linux parport API rather than the lower-level raw port macros used by many of the older backends.

## Important APIs/Data Structures
The key pieces are `mode_map`, `bpck6_send_cmd()`, `bpck6_rd_data_byte()`, `bpck6_wr_data_byte()`, `bpck6_open()`, `bpck6_probe_unit()`, `bpck6_wait_for_fifo()`, and the register/block callbacks stored in `struct pi_protocol bpck6`. `pi->private` is used as a flag holder, currently for the `fifo_wait` quirk.

## Control Flow
Probe can use `bpck6_test_port()` to translate parport capabilities into the maximum protocol mode, and `bpck6_probe_unit()` temporarily drops to the lowest mode to see whether a specific chained unit responds. Connection runs through `bpck6_open()`, which performs the command-prefix handshake, negotiates the mode, and optionally enables an output line; data transfers then use prefixed block commands and choose SPP, bidirectional, or EPP transfer primitives according to `mode_map`.

## Dependencies
This file depends on `linux/parport.h`, parport port-operation methods such as `epp_read_data()` and `epp_write_addr()`, and the generic `pata_parport` protocol registration API. It also expects the parport layer to report truthful capability bits such as `PARPORT_MODE_EPP` and `PARPORT_MODE_TRISTATE`.

## Integration Points
Like the older BACKPACK backend, this one exposes `max_units = 255`, so the `pata_parport` core can probe or manually attach specific unit numbers. The backend integrates with the core via `module_pata_parport_driver(bpck6)` and logs the unit, mode, and port once a Series 6 device is attached.

## Risks
`bpck6_connect()` does not return an error even though `bpck6_open()` can fail, so failure propagation is weaker than in most other backends. The backend also mixes mode negotiation, register access, and FIFO quirks across several transport styles, so subtle parport-driver behavior differences can directly affect correctness.

## Test/Build Signals
The main runtime signals are the parport capability debug message, the success or failure of `bpck6_probe_unit()`, and the final adapter log line. Build success requires both the `pata_parport` interfaces and parport EPP helpers to be available.

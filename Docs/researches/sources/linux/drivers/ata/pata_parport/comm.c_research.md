# Research: sources/linux/drivers/ata/pata_parport/comm.c
## Purpose
This file provides the low-level protocol implementation for older DataStor Commuter parallel IDE adapters. It lets the `pata_parport` core talk to the device through 4-bit, 8-bit, and several EPP transfer modes.

## Important APIs/Data Structures
`struct pi_protocol comm` is backed by `comm_read_regr()`, `comm_write_regr()`, `comm_read_block()`, `comm_write_block()`, `comm_connect()`, `comm_disconnect()`, and `comm_log_adapter()`. The `cont_map` table and `P1/P2` sequencing macros encode the adapter-specific taskfile bank switching.

## Control Flow
Connection runs a fixed wakeup sequence that snapshots and later restores the host port state. Register and data operations then dispatch on `pi->mode`, with low modes using explicit nibble or byte handshakes and high modes using EPP-style accessors over the extended port window.

## Dependencies
The backend depends entirely on the generic `pata_parport` core contract plus the I/O macros from `pata_parport.h`. It has no dedicated discovery callbacks, so protocol validation falls back to the core's generic register test.

## Integration Points
Registration uses the standard helper macro and advertises `max_mode = 5` with `epp_first = 2`, which tells the core where the backend begins requiring an 8-port-capable EPP address space. The log path gives userspace the chosen transfer mode and configured delay.

## Risks
The write path explicitly warns about byte-swapped writes in the block-transfer routines, making it easy to introduce subtle corruption if higher layers ever make assumptions about raw ordering. Because there is no protocol-specific self-test, the backend also depends heavily on the core's simple echo checks for hardware validation.

## Test/Build Signals
The mode string in `comm_log_adapter()` is the clearest runtime signal because it shows which transfer style the probe selected. Build integration is otherwise straightforward and entirely mediated by the `PATA_PARPORT_COMM` symbol and helper registration macro.

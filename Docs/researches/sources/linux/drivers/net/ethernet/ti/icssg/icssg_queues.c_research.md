# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_queues.c

## Purpose
`icssg_queues.c` provides minimal helpers to pop, push, and inspect ICSSG MIIG hardware queues through the `miig_rt` regmap.

## Important APIs and Data Structures
Exported APIs are `icssg_queue_pop()`, `icssg_queue_push()`, and `icssg_queue_level()`. They operate on `struct prueth`, a queue number, and MIIG queue data/count register offsets.

## Control Flow
`icssg_queue_pop()` rejects queue numbers at or above 64, reads the queue count register, returns `-EINVAL` when the queue is empty, otherwise reads and returns the queue data register. `icssg_queue_push()` rejects invalid queues and writes an address to the queue data register. `icssg_queue_level()` returns zero for invalid queues, otherwise returns the queue count.

## Dependencies
The file depends on `regmap` and the driver's `struct prueth`. It duplicates queue offset constants also used in `icssg_config.c`, so the constants must remain aligned with hardware.

## Integration Points
`icssg_config.c` uses these helpers for firmware management command, response, and timestamp queues. `icssg_prueth.c` uses them for TX timestamp response retrieval through `emac_get_tx_ts()`.

## Risks
Empty queue and invalid queue both map to `-EINVAL` in `icssg_queue_pop()`, which can hide programming errors in polling callers. `icssg_queue_push()` silently ignores invalid queues, which may make bad queue IDs difficult to diagnose. Address width is `u16` on push but `u32` on pop, so callers must ensure queue entries fit the firmware descriptor address format.

## Test and Build Signals
Build coverage is from exported symbols used by configuration and timestamp paths. Runtime validation includes firmware management commands completing, TX timestamp queue processing, no repeated command timeouts, and queue-level readings matching descriptor availability during debug.

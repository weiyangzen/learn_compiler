# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_ids_map_extended.h

## Purpose
This auto-generated header defines the Gaudi2 asynchronous event catalog used to translate firmware or fabric-controller interrupt/event IDs into CPU-visible IDs plus policy metadata. It is effectively a static ABI table for error handling, telemetry, and reset decisions.

## Important APIs/Data Structures
- `enum event_reset_type` classifies each event as `NONE`, `COMPUTE`, or `HARD` reset worthy.
- `struct gaudi2_async_events_ids_map` is the core record: `fc_id`, `cpu_id`, `valid`, `msg`, `reset`, and a 64-byte `name`.
- `gaudi2_irq_map_table[]` is a large static mapping table. Early entries are reserved/invalid; later entries map concrete faults and status events such as PCIe errors, TPC/MME ECC conditions, NIC queue-manager events, power-brake events, and heartbeat/status signals.

## Control Flow
The header contains no executable logic. Runtime flow is implied: consumer code receives an event ID, indexes or scans `gaudi2_irq_map_table`, verifies `valid`, optionally checks `msg` to decide whether the event should be surfaced as a message, and then uses `reset` to select the recovery path. The ordering of the array makes the table itself the control structure.

## Dependencies
This file is self-contained and depends only on standard C types. Its real dependency is semantic: consumers must interpret `fc_id`, `cpu_id`, and `reset` consistently with firmware-generated event numbering.

## Integration Points
- Interrupt/error dispatch code that converts raw event IDs into readable names.
- Reset-management logic that escalates selected events to compute reset or hard reset.
- Telemetry and health-reporting paths that expose named events to host software or logs.

## Risks
- The file is auto-generated, so driver code must not assume hand-curated stability beyond the generated ABI.
- Invalid placeholder entries mean callers must gate on `valid` before using names or policy.
- `msg` and `reset` are policy bits encoded in data rather than types; misuse can cause over-reporting or under-recovery.
- The table is large and positional, so accidental off-by-one indexing would be severe.

## Test/Build Signals
Build impact is mostly compile-time inclusion. Useful validation signals are successful compilation of event consumers, boot-time interrupt decoding, and fault-injection coverage that confirms representative ECC, PCIe, NIC, and reset-request events map to the expected name and reset class.

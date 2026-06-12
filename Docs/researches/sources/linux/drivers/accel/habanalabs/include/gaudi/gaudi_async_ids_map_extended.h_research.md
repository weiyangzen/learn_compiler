# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_async_ids_map_extended.h

## Purpose
This auto-generated header defines a host-side lookup table that maps Gaudi asynchronous event fabric-controller IDs (`fc_id`) to CPU-visible IDs, validity flags, and human-readable names. It is the semantic bridge between raw event numbers and dispatch or debug-facing identifiers.

## Important APIs/data structures
Primary data structures:
- `struct gaudi_async_events_ids_map`: contains `fc_id`, `cpu_id`, `valid`, and `name[64]`.
- `static struct gaudi_async_events_ids_map gaudi_irq_map_table[]`: a full event-indexed table covering the Gaudi asynchronous event space.

Important properties of the table:
- Some entries are marked invalid with `valid = 0` and an empty name, so the table encodes holes in the event space.
- Some ranges collapse multiple fabric events onto one CPU ID, especially for grouped error categories such as several TPC or SRAM events sharing a CPU-facing interrupt line.
- Tail entries cover queue-manager, NIC queue-pair, firmware, and environment events, aligning with the late IDs in `gaudi_async_events.h`.

## Control flow
This file is data-only, but it defines a typical event-routing flow:
1. An incoming event/fabric ID indexes the table.
2. Code checks `valid`.
3. If valid, code obtains `cpu_id` for dispatch or routing and `name` for diagnostics.
4. Invalid entries can be ignored, rejected, or treated as unknown events.

Because the array is static and ordered, consumers likely use direct indexing rather than searching.

## Dependencies
Direct dependencies:
- None beyond basic C types already implied by standard compilation.

Implicit dependencies:
- Numeric alignment with `enum gaudi_async_event_id`.
- Interrupt dispatch code expecting CPU IDs and validity semantics.
- Logging paths that print `name`.

## Integration points
- IRQ demultiplexing between event fabric IDs and CPU-side handlers.
- Diagnostics, tracing, and debug dumps that need stable event names.
- Consistency checks against the event enum; this file is useful only if the numeric positions match the event namespace exactly.

## Risks
- As a generated static table, any drift from the event enum would cause subtle routing bugs.
- Shared `cpu_id` values across multiple fabric events mean downstream code cannot always recover the precise original source from CPU ID alone.
- The table is defined as `static` in a header, so each translation unit that includes it gets its own copy. That is acceptable for read-only lookup data but increases object size and requires deliberate inclusion discipline.

## Test/build signals
- Build signal is successful inclusion and array compilation.
- Useful verification includes checking that table size matches `GAUDI_EVENT_SIZE`, that valid entries line up with the enum, and that runtime logs display the expected names for delivered events.
- This file provides stronger self-description than the raw event enum because it includes names and validity state, but no static assertions are embedded.


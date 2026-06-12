# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/bufq/src/bufq.c

## Purpose
Implements CSS host/SP buffer queues, event queues, queue ID mapping, and queue diagnostics.

## Important APIs/Data Structures
`struct sh_css_queues` stores host2sp/sp2host buffer queue handles, PSYS and ISYS event queues, and tagger command queue. Static maps track buffer-type-to-queue IDs and queue availability. Public APIs mirror `ia_css_bufq.h`.

## Control Flow
`ia_css_queue_map_init()` resets availability and mappings. Mapping reserves queues A/B for parameter sets and assigns dynamic types from queue C upward. `ia_css_bufq_init()` initializes remote queue handles using offsets into `struct host_sp_queues`. Enqueue/dequeue paths validate arguments, select a queue handle, and call `ia_css_queue_enqueue/dequeue()` or event queue send/recv.

## Dependencies
Uses queue/event queue helpers, SP firmware info, host/SP queue layouts, CSS debug logging, and buffer type definitions.

## Integration Points
Used by buffer scheduling, SP event delivery, ISYS event delivery, and tagger command submission.

## Risks
Mapping uses asserts for many invariants, including queue exhaustion. `bufq_get_qhandle()` must match queue type to the correct stored handle. Polled event dequeue intentionally avoids trace logging to prevent log flooding.

## Test/Build Signals
Build validates offsets and queue APIs. Runtime should test init before use, invalid arguments, full/empty queues, mapping/unmapping, and queue dump counts.

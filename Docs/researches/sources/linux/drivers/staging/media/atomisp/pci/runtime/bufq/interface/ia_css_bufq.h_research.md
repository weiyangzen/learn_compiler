# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/bufq/interface/ia_css_bufq.h

## Purpose
Declares the host/SP buffer and event queue API used by CSS runtime communication.

## Important APIs/Data Structures
Defines `BUFQ_EVENT_SIZE`. APIs initialize queue maps and queues, map buffer types to internal queue IDs, query mappings, enqueue/dequeue buffers, enqueue/dequeue PSYS and ISYS events, enqueue tagger commands, deinitialize, and dump queue states.

## Control Flow
No executable flow. The interface represents host-to-SP buffer queues, SP-to-host queues, event queues, and tagger command queues.

## Dependencies
Includes CSS type support, queue ID definitions, buffer types, and error codes.

## Integration Points
Used by runtime buffer scheduling and SP communication code.

## Risks
Callers must initialize both mapping and queue handles before enqueue/dequeue. Event arrays must be exactly four bytes.

## Test/Build Signals
Compile validates declarations. Runtime should test queue map lifecycle, buffer enqueue/dequeue, event traffic, and dump output.

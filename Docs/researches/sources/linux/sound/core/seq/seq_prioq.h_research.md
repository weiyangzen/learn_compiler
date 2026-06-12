# Research: sources/linux/sound/core/seq/seq_prioq.h

## Purpose
`seq_prioq.h` declares the ALSA sequencer priority-queue abstraction used to hold scheduled event cells before dispatch.

## Important APIs/Data Structures
`struct snd_seq_prioq` contains `head`, `tail`, a `cells` count, and a spinlock. Declared APIs cover construction/destruction, cell enqueue/dequeue, count query, client-leave cleanup, and remove-events filtering.

## Control Flow
Queue owners allocate with `snd_seq_prioq_new()`, enqueue prepared `snd_seq_event_cell` objects with `snd_seq_prioq_cell_in()`, periodically pop due cells through `snd_seq_prioq_cell_out()`, and destroy with `snd_seq_prioq_delete()`.

## Dependencies
The header includes `seq_memory.h`, binding the queue to sequencer event-cell pools and the cell free path. Timestamp semantics come from the implementation's dependency on `seq_timer.h`.

## Integration Points
`struct snd_seq_queue` embeds two pointers to this abstraction, one for tick events and one for real-time events. Queue cleanup and client removal rely on the exported cleanup functions.

## Risks
The abstraction exposes raw cell pointers; ownership transfers to the prioq after successful enqueue and back to the caller after dequeue. Callers must free dequeued cells after dispatch failure paths as appropriate.

## Test/Build Signals
Compile coverage is tied to sequencer queue builds. Runtime validation should check enqueue/dequeue order, count stability, delete draining, and flush behavior from queue removal APIs.

# Research: sources/linux/sound/core/seq/seq_memory.h

## Purpose
`seq_memory.h` declares the internal event-cell and pool interfaces used by the ALSA sequencer to buffer events safely between clients, queues, and dispatch paths.

## Important APIs/Data Structures
`union __snd_seq_event` aliases legacy sequencer events with optional UMP events and a raw packed layout. `struct snd_seq_event_cell` wraps one event packet, its owning pool, and a `next` link used both for free lists and chained variable data. `struct snd_seq_pool` tracks the allocated cell block, free list, total size, allocation counter, close state, wait queue, statistics, and pool spinlock.

## Control Flow
Callers allocate and initialize a pool with `snd_seq_pool_new()` and `snd_seq_pool_init()`, duplicate incoming events with `snd_seq_event_dup()`, then release cells through `snd_seq_cell_free()`. During shutdown, callers mark the pool closing, wait for outstanding cells in `snd_seq_pool_done()`, and delete with `snd_seq_pool_delete()`.

## Dependencies
The header depends on `<sound/seq_kernel.h>` for event definitions and `<linux/poll.h>` for poll support. UMP-specific layout is gated by `CONFIG_SND_SEQ_UMP`.

## Integration Points
The pool and event-cell types are consumed by FIFO, priority queue, queue, client manager, MIDI conversion, and proc/info code. The `DEFINE_FREE(snd_seq_port...)` style in nearby headers pairs with this module's explicit lock/free conventions.

## Risks
`snd_seq_unused_cells()` computes `total_elements - counter`, where `counter` is cells in use; callers must read it as free capacity despite the confusing name relationship to `snd_seq_pool_available()` in the C file. Event cell `next` is overloaded for free-list and event-chain linkage, so double-free or stale chained pointers can corrupt the pool.

## Test/Build Signals
Compile coverage depends on `CONFIG_SND_SEQUENCER`; UMP layout coverage requires `CONFIG_SND_SEQ_UMP`. Runtime validation is visible through pool statistics and successful allocation/free behavior under queued MIDI/SysEx workloads.

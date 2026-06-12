# Research: sources/linux/sound/core/seq/seq_prioq.c

## Purpose
`seq_prioq.c` implements the ALSA sequencer priority queue used for scheduled tick-time and real-time events. It orders events by timestamp while preserving FIFO order for equal timestamps unless priority flags request earlier insertion.

## Important APIs/Data Structures
The exported queue APIs are `snd_seq_prioq_new()`, `snd_seq_prioq_delete()`, `snd_seq_prioq_cell_in()`, `snd_seq_prioq_cell_out()`, `snd_seq_prioq_avail()`, `snd_seq_prioq_leave()`, and `snd_seq_prioq_remove_events()`. It operates on `struct snd_seq_prioq`, a spinlock-protected linked list of `snd_seq_event_cell` objects.

## Control Flow
Insertion fast-path appends to the tail when a non-priority event is later than the current tail. Otherwise it walks the list to find the timestamp insertion point, inserting priority events before equal-time events. Dequeue returns the head only if no current-time argument is supplied or the head timestamp is due. Removal helpers walk the list, unlink matching cells, and free them back to their pools.

## Dependencies
The file depends on `seq_timer.h` timestamp comparison helpers and `seq_memory.h` for event cells and freeing. It uses kernel spinlocks and list-like singly linked traversal.

## Integration Points
`seq_queue.c` owns one priority queue for tick timestamps and one for real-time timestamps per sequencer queue. Client-leave and remove-events paths delegate cell pruning to this file.

## Risks
Insertion is O(n), and the code includes a defensive loop counter for corrupted or cyclic lists. Timestamp type mismatches are assumed not to happen within one prioq. Removal matching must free variable chained event cells correctly through `snd_seq_cell_free()`.

## Test/Build Signals
Runtime signals include scheduled events dispatching in timestamp order, priority events preceding equal-time non-priority events, queue availability counts, and correct removal on client exit or flush requests.

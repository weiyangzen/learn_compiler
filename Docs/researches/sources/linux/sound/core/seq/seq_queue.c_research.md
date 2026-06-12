# Research: sources/linux/sound/core/seq/seq_queue.c

## Purpose
`seq_queue.c` manages ALSA sequencer timing queues. A queue owns tick and real-time priority queues, a sequencer timer, ownership/permission state, and the set of clients using it.

## Important APIs/Data Structures
Primary APIs include `snd_seq_queue_get_cur_queues()`, `snd_seq_queue_alloc()`, `snd_seq_queue_delete()`, `queueptr()`, `snd_seq_queue_find_name()`, `snd_seq_check_queue()`, `snd_seq_enqueue_event()`, access/owner/timer setters, `snd_seq_queue_use()`, `snd_seq_queue_client_leave()`, `snd_seq_queue_remove_cells()`, and `snd_seq_control_queue()`. `queue_list[]` is the global queue registry protected by `queue_list_lock`.

## Control Flow
Allocation constructs a `snd_seq_queue`, creates two prioqs and a timer, marks the owner as a user, and inserts it into the global array. Enqueue converts relative timestamps to absolute queue time, inserts into the tick or real-time prioq, and triggers `snd_seq_check_queue()`. The check loop prevents reentrancy, drains due cells from both prioqs, and dispatches with a per-call processing cap. Control events start, continue, stop, set tempo, set position, or skew the timer and broadcast timer-port notifications.

## Dependencies
The file depends on `seq_memory`, `seq_prioq`, `seq_timer`, `seq_clientmgr`, `seq_fifo`, and proc/info support. It uses bitmaps for client users, use locks for queue lifetime, spinlocks for ownership/check state, and a mutex for timer open/close.

## Integration Points
System Timer port events call `snd_seq_control_queue()`. Timer interrupts call `snd_seq_check_queue()`. Client shutdown calls `snd_seq_queue_client_leave()` to delete owned queues and flush events from shared queues.

## Risks
Queue access combines owner, user lock, kernel lock, and client bitmap state; races can appear if callers bypass `queueptr()`/`queuefree()`. The dispatch cap prevents starvation but can delay large backlogs. Timer open/close is retried with defaults, which may hide invalid timer configuration until runtime.

## Test/Build Signals
Useful signals include queue allocation/deletion counts, start/stop/tempo notifications from the system timer port, scheduled event dispatch order, client-leave cleanup, and `/proc` queue information when procfs support is enabled.

# Research: sources/linux/sound/core/seq/seq_memory.c

## Purpose
`seq_memory.c` implements the ALSA sequencer event-cell memory manager. It allocates fixed-size `snd_seq_event_cell` objects from per-client pools, duplicates events into cells for queueing, handles variable-length event payloads such as SysEx, and exposes pool diagnostics for proc/info output.

## Important APIs/Data Structures
Key exported APIs are `snd_seq_dump_var_event()`, `snd_seq_expand_var_event()`, `snd_seq_expand_var_event_at()`, `snd_seq_cell_free()`, `snd_seq_event_dup()`, `snd_seq_pool_init()`, `snd_seq_pool_mark_closing()`, `snd_seq_pool_done()`, `snd_seq_pool_new()`, `snd_seq_pool_delete()`, `snd_seq_pool_poll_wait()`, and `snd_seq_info_pool()`. The implementation centers on `struct snd_seq_pool` and `struct snd_seq_event_cell` from `seq_memory.h`, with `SNDRV_SEQ_EXT_USRPTR` and `SNDRV_SEQ_EXT_CHAINED` marking external payload representation.

## Control Flow
Variable-length data is validated with `get_var_len()`, streamed through `dump_var_event()`, or copied into a linear buffer through `expand_var_event()`. `snd_seq_event_dup()` allocates a primary cell, copies the fixed event packet, then decomposes variable payloads into additional chained cells. `snd_seq_cell_free()` returns the primary and chained cells to the pool and wakes blocked writers once the room watermark is satisfied.

## Dependencies
The file depends on Linux allocation, wait queue, user-copy, signal, and spinlock primitives, plus ALSA sequencer event helpers from `<sound/seq_kernel.h>`. It includes `seq_queue.h`, `seq_info.h`, and `seq_lock.h` for integration with queued dispatch and diagnostics.

## Integration Points
Sequencer clients use pools to stage events before FIFO or priority-queue insertion. MIDI and virtual MIDI code call the variable-event dump/expand helpers for SysEx. Queue and priority-queue code eventually call `snd_seq_cell_free()` after dispatch or removal.

## Risks
Variable events cross kernel, user, and chained-cell representations, so length-mask errors or incorrect flags can cause truncation, `-EFAULT`, or skipped data. Pool teardown waits until the in-use counter reaches zero; leaked cells can stall cleanup. Blocking allocation temporarily releases a caller mutex, so callers must tolerate state changes after wakeup.

## Test/Build Signals
Build coverage comes from ALSA sequencer compilation with `CONFIG_SND_SEQUENCER`. Runtime signals include successful event allocation/free accounting in `snd_seq_info_pool()`, poll wakeups after freeing cells, and SysEx round trips through MIDI and virtual MIDI paths.

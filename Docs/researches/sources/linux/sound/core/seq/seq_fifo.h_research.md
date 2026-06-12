# Research: sources/linux/sound/core/seq/seq_fifo.h

Purpose

This header defines the ALSA sequencer FIFO object and declares FIFO operations used by the sequencer client manager.

Important APIs/Data Structures

- `struct snd_seq_fifo` contains an event-cell pool, head/tail pointers, cell count, spinlock, use lock, wait queue, and overflow counter.
- Declared APIs allocate/delete, enqueue events, lock/unlock from release, dequeue cells, put cells back, clear, poll, resize, and query unused cells.
- Guard macros wrap use-lock acquisition for scoped FIFO protection.

Control Flow

Client manager creates a FIFO for user clients, dispatchers enqueue events, readers dequeue and return cells, poll waits on the FIFO wait queue, and release/delete waits for use locks before freeing state.

Dependencies

It depends on `seq_memory.h` for event-cell pools and `seq_lock.h` for use-lock helpers. It also uses Linux wait queue and spinlock types through included headers.

Integration Points

Included by `seq_clientmgr.h` and implemented by `seq_fifo.c`. It is the input buffering contract for `/dev/snd/seq` user clients.

Risks

Callers must pair FIFO lock/unlock and cell_out/cell_putback correctly. Pool size changes affect userspace queue capacity and write/read blocking behavior.

Test/Build Signals

Compilation of sequencer core validates prototypes. Runtime signals include correct event read order, poll readiness, overflow accounting, pool resize effects, and clean client teardown.

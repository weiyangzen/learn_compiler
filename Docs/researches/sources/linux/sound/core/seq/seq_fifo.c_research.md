# Research: sources/linux/sound/core/seq/seq_fifo.c

Purpose

This file implements FIFO buffering for ALSA sequencer user-client input events. It stores sequencer event cells allocated from a pool, supports blocking/nonblocking dequeue, poll, clear, resize, and overflow accounting.

Important APIs/Data Structures

- Public APIs include `snd_seq_fifo_new`, delete, clear, event_in, cell_out, cell_putback, poll_wait, resize, and unused_cells.
- `struct snd_seq_fifo` stores the pool, head/tail event-cell pointers, cell count, spinlock, use lock, wait queue, and overflow counter.
- Internal `fifo_cell_out` removes a cell from the linked FIFO.

Control Flow

Creation allocates a FIFO object and event-cell pool. Producers call `snd_seq_fifo_event_in`, allocate a cell from the pool, copy an event, append it under lock, and wake readers. Consumers call `snd_seq_fifo_cell_out`; blocking mode waits until cells are available or a signal arrives. `cell_putback` returns consumed cells to the pool. Clear removes queued cells. Resize rebuilds the pool size after clearing or coordinating with use locks.

Dependencies

It depends on sequencer memory-pool helpers from `seq_memory.h`, use locks from `seq_lock.h`, spinlocks, wait queues, scheduling/signal checks, and allocation.

Integration Points

`seq_clientmgr.c` allocates one FIFO for each user client and uses it for read delivery and poll. Event dispatch routes destination events into this FIFO when the destination is a user client.

Risks

Queue and pool accounting must stay synchronized; lost cells can exhaust the pool permanently. Blocking dequeue must release locks around waits and handle signals. Resize and delete must wait for active users through the use lock to avoid use-after-free.

Test/Build Signals

Runtime tests should deliver events to a user client, read them back, poll for input, force overflow, clear queues, resize pools, and interrupt blocking reads with signals.

# Research: sources/linux/net/rds/ib_ring.c

## Purpose
`ib_ring.c` provides compact circular-ring accounting for RDS/IB send and receive work requests. It tracks allocated and freed WR slots without storing queue elements itself.

## Important APIs/Data Structures
The file exports `rds_ib_ring_init`, `rds_ib_ring_resize`, `rds_ib_ring_alloc`, `rds_ib_ring_free`, `rds_ib_ring_unalloc`, `rds_ib_ring_empty`, `rds_ib_ring_low`, `rds_ib_ring_oldest`, and `rds_ib_ring_completed`. The central data structure is `struct rds_ib_work_ring`, whose key fields are `w_nr`, `w_alloc_ptr`, `w_alloc_ctr`, `w_free_ptr`, and atomic `w_free_ctr`. It also defines `rds_ib_ring_empty_wait` for shutdown waiters.

## Control Flow
Allocation computes used entries from allocation and free counters, returns up to the requested number of available slots, and advances the allocation pointer/counter. Freeing advances the free pointer, atomically increments the free counter, and wakes shutdown waiters when the ring becomes empty. `rds_ib_ring_unalloc` rolls back allocations that were reserved but not posted. Completion code uses `rds_ib_ring_oldest` and `rds_ib_ring_completed` to translate a WR id into a count of completed WRs.

## Dependencies
This file includes `rds.h` and `ib.h`. Its consumers are the IB send and receive paths, which supply locking and interpret ring positions as indexes into per-connection WR arrays.

## Integration Points
`ib_send.c` uses the ring to reserve send WRs, roll back partial posts, and free completions. `ib_recv.c` uses the same abstraction for posted receive buffers. Shutdown code can wait on `rds_ib_ring_empty_wait` when draining rings and signaled sends.

## Risks
The code relies on caller-side serialization for allocation and interrupt-side freeing for completions. `rds_ib_ring_unalloc` subtracts from unsigned indices and uses modulo arithmetic, so callers must only unallocate slots most recently reserved. The used calculation assumes `atomic_t` can hold at least `u32`-sized counter values and that counter wrap behaves as expected.

## Test/Build Signals
The strongest signals are stress tests with full send/receive rings, failed post paths that call unalloc, and shutdown drains that wait for empty rings. `BUG_ON(diff > ring->w_nr)` catches accounting corruption during build/runtime validation.

# Research: sources/linux/drivers/infiniband/hw/mana/shadow_queue.h

## Purpose
This header provides a small ring-buffer abstraction used to track kernel UD/GSI work requests until hardware CQEs can be converted into RDMA work completions.

## Important APIs/data structures
- `struct shadow_wqe_header` stores opcode, error code, posted WQE size, and WR ID.
- `struct ud_rq_shadow_wqe` adds receive byte length and source QPN.
- `struct ud_sq_shadow_wqe` is the send shadow entry.
- `struct shadow_queue` tracks producer, consumer, next-to-complete indexes, length, stride, and backing buffer.
- Inline helpers allocate, free, test fullness/emptiness, fetch entries, and advance indexes.

## Control flow
Posting code writes a producer entry and advances `prod_idx`. CQE handling fetches `next_to_complete_idx`, fills status/metadata, advances next-to-complete, and hardware queue tails advance separately. Polling fetches entries between `cons_idx` and `next_to_complete_idx`, emits `ib_wc`, and advances `cons_idx`.

## Dependencies
The header depends on kernel allocation helpers `kvmalloc_array()` and `kvfree()` plus standard integer types. It is included through `mana_ib.h`.

## Integration points
`qp.c` creates and destroys shadow queues for UD/GSI QPs. `wr.c` produces entries on send/receive post. `cq.c` completes and consumes entries while polling CQs or draining GSI sends.

## Risks
`create_shadow_queue()` does not explicitly initialize indexes to zero, so callers rely on the containing QP object being zeroed by RDMA core allocation. The ring does not enforce locking; callers must serialize with CQ/posting locks as appropriate. Fullness uses unmasked index distance and assumes indexes do not wrap in problematic intervals.

## Test/build signals
Build coverage comes through MANA QP/CQ/WR files. Runtime signals are ordered UD/GSI completions with correct WR IDs, no overrun when the ring is full, and no stale completions after QP destruction.

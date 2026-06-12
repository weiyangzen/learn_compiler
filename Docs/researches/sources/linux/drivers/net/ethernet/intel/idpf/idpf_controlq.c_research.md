# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_controlq.c

## Purpose

This file implements IDPF control queue lifecycle and descriptor operations for mailbox send/receive queues. It initializes control queue registers, posts RX buffers, sends messages to hardware, receives completed messages, cleans TX completions, and tears queues down.

## Important APIs/Data Structures

- Public APIs: `idpf_ctlq_init()`, `idpf_ctlq_add()`, `idpf_ctlq_remove()`, `idpf_ctlq_deinit()`, `idpf_ctlq_send()`, `idpf_ctlq_recv()`, `idpf_ctlq_clean_sq()`, and `idpf_ctlq_post_rx_buffs()`.
- `struct idpf_ctlq_info` tracks ring memory, queue type, register offsets, producer/consumer indexes, lock, and buffer/message arrays.
- `struct idpf_ctlq_desc` is the hardware descriptor layout.
- `struct idpf_ctlq_msg` is the software message format used by callers.
- `IDPF_CTLQ_DESC()` and `IDPF_CTLQ_DESC_UNUSED()` index and size rings.

## Control Flow

Queue creation starts in `idpf_ctlq_init()`, which initializes the queue list and calls `idpf_ctlq_add()` for each create-info entry. `idpf_ctlq_add()` allocates queue state, ring resources, RX buffers or TX message-pointer arrays, copies register information, programs queue registers, initializes the lock, and links the queue into `hw->cq_list_head`.

TX flow in `idpf_ctlq_send()` locks the queue, checks free descriptors, fills descriptors from `idpf_ctlq_msg`, stores message pointers for completion, advances `next_to_use`, uses `dma_wmb()`, and writes the tail register. `idpf_ctlq_clean_sq()` checks DD bits, uses `dma_rmb()`, returns original message pointers with status, clears descriptors, and advances `next_to_clean`.

RX flow in `idpf_ctlq_recv()` consumes DD descriptors into caller-provided messages, attaches indirect DMA buffers when present, clears ring ownership of consumed buffers, and advances `next_to_clean`. `idpf_ctlq_post_rx_buffs()` returns buffers to descriptors and advances `next_to_post` before writing the tail.

## Dependencies

This file depends on `idpf_controlq.h` for descriptor formats, register access wrappers such as `idpf_mbx_wr32()`, DMA allocation helpers implemented elsewhere, Linux list handling, spinlocks, and DMA memory barriers.

## Integration Points

`idpf_dev.c` supplies mailbox register offsets through device ops, while higher-level virtchnl/mailbox code calls these APIs to communicate with the control plane. `idpf_controlq_setup.c` provides the ring and buffer allocation/deallocation helpers used during add/remove.

## Risks

Ring index management must preserve one unused descriptor and wrap correctly. Missing DMA barriers could expose partially written descriptors to hardware or stale completion fields to software. TX buffers are owned by upper layers, while RX buffers are owned by the queue until delivered; incorrect cleanup can leak DMA memory or double-free. `idpf_ctlq_recv()` may return `-EBADMSG` while still delivering messages, so callers must inspect counts and statuses carefully.

## Test/Build Signals

Compile with IDPF enabled. Runtime signals include successful mailbox initialization, message send/clean cycles, RX event delivery, recovery from no-message `-ENOMSG`, `-ENOSPC` handling under ring pressure, and clean shutdown without DMA leaks.

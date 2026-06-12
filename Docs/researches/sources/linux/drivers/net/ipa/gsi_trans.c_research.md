# Research: sources/linux/drivers/net/ipa/gsi_trans.c

## Purpose

This file implements the GSI transaction engine. It allocates fixed transaction resources, maps data buffers or immediate-command payloads to scatterlists, formats channel-ring TREs, commits transactions to hardware, tracks transaction state across allocation/commit/pending/completed/polled/free queues, and completes or cancels transactions after GSI events.

## Important APIs/Data Structures

- `enum gsi_tre_type` and `struct gsi_tre` define the 16-byte transfer ring element written to GSI channel rings.
- `gsi_trans_pool_init()`, `gsi_trans_pool_init_dma()`, and their exit/alloc helpers implement preallocated fixed-size pools for scatterlists and DMA-coherent command payloads.
- `gsi_channel_trans_alloc()` and `gsi_trans_free()` manage `struct gsi_trans` instances and reserve/release TRE capacity through `tre_avail`.
- `gsi_trans_cmd_add()`, `gsi_trans_page_add()`, and `gsi_trans_skb_add()` populate transaction scatterlists for immediate commands, pages, and SKBs.
- `gsi_trans_commit()` and `gsi_trans_commit_wait()` write TREs and optionally wait for completion.
- Completion helpers include `gsi_channel_trans_mapped()`, `gsi_channel_trans_complete()`, `gsi_trans_move_complete()`, `gsi_trans_move_polled()`, `gsi_trans_complete()`, and `gsi_channel_trans_cancel_pending()`.
- `gsi_trans_read_byte()` and `gsi_trans_read_byte_done()` issue and clean up a special one-byte TRE outside the normal transaction abstraction.

## Control Flow

- Channel transaction initialization allocates the transaction array, TRE-to-transaction map, and scatterlist pool, then seeds `tre_avail` with `gsi_channel_tre_max()`.
- Allocation reserves the requested TRE count atomically, takes the next transaction slot, allocates a contiguous scatterlist block from the pool, initializes completion/refcount state, and advances `free_id`.
- Add functions populate the scatterlist and DMA metadata. Page/SKB paths call `dma_map_sg()`, while command payloads use preallocated DMA-coherent memory from the command pool and keep `direction = DMA_NONE`.
- Commit formats each scatterlist entry into a TRE. The last TRE carries completion interrupt flags, earlier TREs are chained, command channels encode IPA immediate opcodes, and TX transactions update byte/transaction accounting. If requested, or if no TRE capacity remains, the commit path moves transactions to pending and rings the channel doorbell.
- Completion is driven by `gsi.c` event processing. Completed transactions are moved into the completed queue, NAPI polling marks them polled, `gsi_trans_complete()` unmaps DMA, calls IPA endpoint completion, completes waiters, and frees reserved resources.
- Reset cancellation marks all pending transactions cancelled, moves pending state to committed state, and schedules NAPI so cancellation completes through the normal completion path.

## Dependencies

The file depends on Linux DMA mapping, scatterlist, SKB, page, refcount, completion, bitfield, and allocation APIs. It uses `gsi.h` for channel/transaction state, `gsi_private.h` for ring/doorbell callbacks, `ipa_cmd.h` for immediate command opcodes, `ipa_gsi.h` for release/complete callbacks, and `ipa_data.h` for channel data contracts.

## Integration Points

IPA endpoint TX/RX code allocates transactions, adds SKBs or pages, and commits them. IPA command code allocates command transactions and adds command payloads. `gsi.c` supplies ring virtual addresses, doorbell writes, hardware update checks, and completion events. IPA endpoint callbacks `ipa_gsi_trans_release()` and `ipa_gsi_trans_complete()` handle endpoint-specific resource release after the generic transaction core is done.

## Risks

The pool allocators assume reserved TRE capacity guarantees associated allocations; mismatched `tre_avail`, pool sizing, or `trans_tre_max` can break that guarantee. Ring and transaction indices wrap independently and rely on power-of-two ring sizes and ordered hardware completion. Command transactions deliberately skip DMA unmapping; using the wrong direction would corrupt DMA ownership. `gsi_trans_commit_wait()` uses refcounts and completions, so missing completion events would leak or hang. Reset cancellation must not race with already completed transactions.

## Test/Build Signals

Build checks verify `struct gsi_tre` is exactly `GSI_RING_ELEMENT_SIZE`. Probe-time signals include successful transaction pool allocation for each channel and command payload pool setup for the command channel. Runtime signals include successful DMA mapping/unmapping, doorbell advancement, event-to-transaction lookup, NAPI completion, no transaction-map warnings, and successful synchronous immediate-command waits.

# Research: sources/linux/drivers/net/ipa/gsi_trans.h

## Purpose

This header defines the public GSI transaction interface used by IPA endpoint and command code. It documents `struct gsi_trans`, transaction pool APIs, transaction allocation/add/commit/free functions, and the special single-byte read helper.

## Important APIs/Data Structures

- `IPA_COMMAND_TRANS_TRE_MAX` caps immediate-command transactions at eight TREs.
- `struct gsi_trans` records the owning GSI/channel, cancellation state, reserved and used TRE counts, transfer length, endpoint-private data or command opcode array, scatterlist pointer, DMA direction, refcount/completion, and TX accounting snapshots.
- Pool APIs include normal and DMA-coherent variants: `gsi_trans_pool_init()`, `gsi_trans_pool_alloc()`, `gsi_trans_pool_exit()`, `gsi_trans_pool_init_dma()`, `gsi_trans_pool_alloc_dma()`, and `gsi_trans_pool_exit_dma()`.
- Transaction APIs include `gsi_channel_trans_idle()`, `gsi_channel_trans_alloc()`, `gsi_trans_free()`, `gsi_trans_cmd_add()`, `gsi_trans_page_add()`, `gsi_trans_skb_add()`, `gsi_trans_commit()`, and `gsi_trans_commit_wait()`.
- `gsi_trans_read_byte()` and `gsi_trans_read_byte_done()` coordinate a non-transaction one-byte TRE used by channel logic.

## Control Flow

The header expresses the expected transaction sequence: allocate a transaction with a reserved TRE count, add one or more operations, then commit or commit-and-wait. If an add operation fails, callers free the transaction instead of committing it. Completion is asynchronous unless `gsi_trans_commit_wait()` is used, and endpoint-specific cleanup is performed later by implementation callbacks.

## Dependencies

It includes Linux completion, DMA direction, refcount, and type definitions. It also includes `ipa_cmd.h` for command opcode typing. Callers must supply pages, SKBs, or command payloads that remain valid according to the ownership rules described by the implementation.

## Integration Points

IPA command code uses command transactions for immediate commands and pipeline clear operations. IPA endpoint code uses page/SKB transactions for RX/TX data movement. `gsi.c` and `gsi_trans.c` share deeper internals through `gsi_private.h`, but other modules interact through this header.

## Risks

Callers must request enough TREs up front; the implementation warns or fails if operations exceed the reserved count. DMA direction must match data flow or cache/DMA ownership bugs follow. `data` is endpoint-private except on command transactions, where the union stores command opcodes. Empty transactions are freed on commit, so callers should not expect a completion callback for them.

## Test/Build Signals

Compilation validates all transaction callers against this API. Runtime signals include successful transaction allocation under load, correct `-EMSGSIZE` or mapping failures from add paths, completed waiters for synchronous command transactions, and `gsi_channel_trans_idle()` returning true during quiesce/stop paths.

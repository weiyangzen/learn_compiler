# Research: sources/linux/drivers/net/ethernet/ti/davinci_cpdma.c

## Purpose

`davinci_cpdma.c` implements the shared TI DaVinci/CPSW CPDMA engine used by Ethernet MAC drivers. It manages descriptor pools, TX/RX channel creation, DMA descriptor submission and completion, channel teardown, interrupt masks, extended CPDMA controls, descriptor splitting, and optional TX rate limiting.

## Important APIs/Data Structures

- Exported controller APIs: `cpdma_ctlr_create()`, `cpdma_ctlr_start()`, `cpdma_ctlr_stop()`, `cpdma_ctlr_destroy()`, `cpdma_ctlr_int_ctrl()`, `cpdma_ctlr_eoi()`, RX/TX channel-state readers, and descriptor-count getters/setters.
- Exported channel APIs: `cpdma_chan_create()`, `cpdma_chan_start()`, `cpdma_chan_stop()`, `cpdma_chan_destroy()`, `cpdma_chan_submit*()`, `cpdma_chan_idle_submit*()`, `cpdma_chan_process()`, `cpdma_check_free_tx_desc()`, stats, weights, and rate control.
- `struct cpdma_desc` mirrors hardware descriptor words and stores software token/buffer/length metadata.
- `struct cpdma_desc_pool` abstracts descriptor memory backed by on-chip SRAM via ioremap or coherent DMA memory via `dma_alloc_coherent()`, tracked with `gen_pool`.
- `struct cpdma_ctlr` owns global state, MMIO parameters, descriptor pool, controller lock, channel table, and RX/TX descriptor budgets.
- `struct cpdma_chan` tracks head/tail descriptor queue, channel registers, state, lock, descriptor count, handler callback, direction, stats, interrupt register offsets, weight, and shaper rate.

## Control Flow

- `cpdma_ctlr_create()` allocates controller state, copies `cpdma_params`, creates the descriptor pool, and splits descriptors between RX and TX by default.
- `cpdma_ctlr_start()` optionally soft-resets hardware, clears HDP/CP registers, disables old masks, enables TX/RX control, marks the controller active, starts existing channels, and applies rate/priority settings.
- `cpdma_chan_create()` maps logical channel numbers into TX or RX channel table slots, initializes register pointers and interrupt masks, installs the callback, and resplits descriptor budgets.
- Submission APIs fill a `submit_info`, validate active or non-teardown state, allocate a descriptor, map or sync the buffer, write hardware/software descriptor fields, enqueue the descriptor, and write `rxfree` for RX channels.
- `cpdma_chan_process()` repeatedly calls `__cpdma_chan_process()` up to a quota. Processing checks ownership, computes output length/status, advances the head, writes completion pointer, requeues EOQ chains if needed, unmaps/syncs buffers, frees descriptors, and invokes the caller callback.
- `cpdma_chan_stop()` marks teardown, masks interrupts, writes teardown command, waits for teardown completion, processes completed descriptors, and calls handlers for remaining descriptors with teardown status before returning to idle.

## Dependencies

- Linux DMA mapping APIs, MMIO accessors, spinlocks, genalloc descriptor pools, delay helpers, and module exports.
- Public parameter/control definitions from `davinci_cpdma.h`.
- Hardware users must provide MMIO base/register windows, descriptor memory configuration, bus frequency for shaping, and callback functions.

## Integration Points

- `davinci_emac.c` creates a CPDMA controller and TX/RX channels, uses idle submissions to prefill RX, submits TX SKBs, processes channels from NAPI, and tears channels down during stop/timeouts.
- Other TI Ethernet drivers can use the same exported CPDMA API if they provide `cpdma_params`.
- Interrupt acknowledgement uses `cpdma_ctlr_eoi()` with CPDMA EOI vector values defined in the header.
- Extended controls are available only when `has_ext_regs` is true and the controller is active.

## Risks

- This snapshot contains duplicated statements and a duplicated function declaration line in visible excerpts, such as repeated allocation assignments and repeated `static int __cpdma_chan_process(...)`, which are compile-risk signals if they are present literally.
- `_cpdma_control_set()` and `_cpdma_control_get()` take `&controls[control]` before validating `control`, so invalid indices could access out of bounds before returning `-ENOENT`.
- Descriptor pool creation and teardown correctness depend on all descriptors being returned; pool destroy warns if allocations leak.
- Rate limiting requires lower TX channels to be rate-limited in order; invalid ordering returns errors and may surprise callers.
- Submission uses `skb`/buffer ownership through opaque tokens; callback behavior must free or recycle buffers consistently.

## Test/Build Signals

- Build should cover CPDMA users such as DaVinci EMAC and CPSW-style drivers.
- Runtime signals include successful descriptor pool creation, stable RX prefill, NAPI TX/RX completion, clean stop/teardown without descriptor leaks, and no host-error interrupts.
- Tests should exercise mapped and unmapped submissions, RX/TX teardown, descriptor weight changes, RX descriptor count changes, and TX rate limiting with extended registers.

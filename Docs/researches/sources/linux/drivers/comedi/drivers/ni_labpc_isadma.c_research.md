# Research: sources/linux/drivers/comedi/drivers/ni_labpc_isadma.c

## Purpose
This file implements optional ISA DMA support for Lab-PC analog-input streaming. It isolates DMA buffer sizing, programming, draining, and terminal-count handling from the main Lab-PC core.

## Important APIs/data structures
- `LABPC_ISADMA_BUFFER_SIZE` sets the single DMA buffer capacity.
- `labpc_suggest_transfer_size()` derives a transfer size from conversion rate with a target fill time of roughly one third of a second.
- `labpc_setup_dma()` sizes and programs the DMA descriptor and sets `CMD3_DMAEN | CMD3_DMATCINTEN` in shared state.
- `labpc_drain_dma()` disables the current transfer, computes residue and leftover sample counts, writes samples into the Comedi buffer, and adjusts the next descriptor size.
- `labpc_handle_dma_status()` interprets Lab-PC status bits to decide whether a DMA terminal-count or external-stop condition occurred.
- `labpc_init_dma_chan()` and `labpc_free_dma_chan()` manage allocation/lifetime of the `comedi_isadma` object.

## Control flow
- The common Lab-PC command path calls `labpc_setup_dma()` when it chooses `isa_dma_transfer`.
- On interrupt, `labpc_interrupt()` in the common file calls `labpc_handle_dma_status()`, which may invoke the local `handle_isa_dma()` helper.
- `handle_isa_dma()` drains the finished transfer, reprograms DMA if data remains, and clears the DMA terminal-count interrupt latch.
- DMA allocation is deliberately restricted to ISA channels 1 and 3.

## Dependencies
- Depends on `ni_labpc.h` and `ni_labpc_regs.h` for shared state and register bits.
- Uses Comedi ISA DMA helpers from `comedi_isadma.h`.
- Exports its functions so the main ISA Lab-PC driver can link them conditionally.

## Integration points
- Called only through the interfaces declared in `ni_labpc_isadma.h`.
- Shares `labpc_private` state with `ni_labpc_common.c`, especially `count`, `cmd3`, `stat1`, `stat2`, `dma`, and byte-write callbacks.

## Risks
- DMA behavior assumes residue is normally zero except for external-stop-trigger cases; if hardware violates that assumption, sample accounting becomes wrong.
- Valid DMA channels are hard-coded to 1 and 3, so user configuration outside that set silently yields no DMA allocation.
- Because transfer size depends on requested `convert_arg`, pathological timing requests can push the code toward minimum-size interrupt churn.

## Test/build signals
- Build signal: standalone helper module with exported GPL symbols.
- Runtime signal: DMA setup only happens when the common AI command path explicitly selects the DMA transfer mode.
- No tests exist in file; verification is whether DMA-backed streaming drains correctly and re-arms when leftover samples remain.

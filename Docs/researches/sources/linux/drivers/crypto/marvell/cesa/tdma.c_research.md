# Research: sources/linux/drivers/crypto/marvell/cesa/tdma.c

## Purpose
Provides the generic TDMA helper layer used by Marvell CESA request implementations. It owns descriptor chaining, DMA launch preparation, completion processing, and helper routines that higher-level cipher and hash code use to express SRAM transfers and operation descriptors.

## Important APIs/Data Structures
- `mv_cesa_req_dma_iter_next_transfer()` advances combined request and scatter-gather traversal.
- `mv_cesa_dma_prepare()`, `mv_cesa_dma_step()`, and `mv_cesa_dma_cleanup()` are the core request lifecycle hooks.
- `mv_cesa_tdma_chain()` appends request-local descriptor chains onto the engine software chain.
- `mv_cesa_tdma_process()` interprets TDMA completion status and updates the active chain bookkeeping.
- `mv_cesa_dma_add_result_op()`, `mv_cesa_dma_add_op()`, `mv_cesa_dma_add_data_transfer()`, `mv_cesa_dma_add_dummy_launch()`, `mv_cesa_dma_add_dummy_end()`, and `mv_cesa_dma_add_op_transfers()` build descriptor sequences.

## Control Flow
- Higher-level code allocates a request-local `mv_cesa_tdma_chain` and populates it via the `mv_cesa_dma_add_*` helpers.
- `mv_cesa_dma_prepare()` rewrites SRAM-relative addresses for the selected engine instance and adjusts embedded operation descriptors.
- `mv_cesa_tdma_chain()` links prepared per-request chains into `engine->chain_sw`, optionally forcing a chain break when state registers must be programmed first.
- `mv_cesa_dma_step()` promotes the software chain to hardware ownership, programs TDMA registers, and launches execution.
- `mv_cesa_tdma_process()` walks completion state, detaches completed requests, and tells upper layers whether processing is still in progress.

## Dependencies
- Entirely depends on `cesa.h` for descriptor definitions, register offsets, engine state, DMA pools, and operation adjustment helpers.
- Uses kernel DMA pool APIs and MMIO register accessors.

## Integration Points
- Called by `hash.c` and other CESA algorithm sources to translate logical crypto work into TDMA descriptor graphs.
- Updates shared engine chain fields, so its behavior directly affects request pipelining across the CESA engine.

## Risks
- Queue chaining and break conditions are timing-sensitive; an incorrect `BREAK_CHAIN` or `SET_STATE` interpretation can corrupt later requests.
- Descriptor cleanup must match allocation types exactly because both TDMA descriptors and operation payloads are pool-backed.
- Address rewriting between SRAM-local and device-visible DMA space is easy to get wrong during maintenance.

## Test/Build Signals
- Build signal: this file is infrastructure and is only useful when CESA capabilities enable TDMA paths.
- Runtime signals include successful chained execution of multi-fragment hash or cipher requests and absence of stuck chains or incomplete cleanup.
- Regression testing should stress fragmented SG inputs, back-to-back requests with IV/state dependencies, and DMA-result versus dummy-end chain tails.

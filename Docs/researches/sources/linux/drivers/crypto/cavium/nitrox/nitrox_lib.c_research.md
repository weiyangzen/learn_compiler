# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_lib.c

## Purpose
- Allocates and frees Nitrox common software resources: packet-input queues, AQM queues, and the DMA pool used for per-context crypto state.

## Important APIs/Data Structures
- Queue lifecycle helpers: `nitrox_cmdq_init()`, `nitrox_cmdq_reset()`, `nitrox_cmdq_cleanup()`, `nitrox_alloc_pktin_queues()`, `nitrox_free_pktin_queues()`, `nitrox_alloc_aqm_queues()`, and `nitrox_free_aqm_queues()`.
- Context-pool helpers: `create_crypto_dma_pool()`, `destroy_crypto_dma_pool()`, `crypto_alloc_context()`, and `crypto_free_context()`.
- Public lifecycle entry points: `nitrox_common_sw_init()` and `nitrox_common_sw_cleanup()`.

## Control Flow
- `nitrox_common_sw_init()` creates the context DMA pool first, then allocates packet-input queues, then AQM queues, unwinding earlier allocations on failure.
- `nitrox_cmdq_init()` allocates one coherent queue buffer with extra padding, aligns the DMA/base pointers, initializes locks/lists/work items, and zeros counters.
- `crypto_alloc_context()` allocates a small host-side header plus a DMA-pool-backed hardware context region and returns the host header wrapper.
- Cleanup tears down AQM queues, packet queues, and finally the context pool in reverse order.

## Dependencies
- Uses DMA coherent allocation, DMA pools, workqueues, cpumask-related includes, and Nitrox queue/device definitions.
- Depends on CSR offset macros from `nitrox_csr.h` to precompute doorbell and completion-register addresses.

## Integration Points
- HAL configuration in `nitrox_hal.c` assumes these queues already exist and contain valid DMA base addresses.
- AEAD and skcipher front-ends depend on `crypto_alloc_context()` / `crypto_free_context()` to obtain persistent device contexts.
- ISR registration uses the queue arrays and completion CSR pointers initialized here.

## Risks
- Queue setup precomputes CSR addresses into each `nitrox_cmdq`; any mismatch between queue numbering and hardware register layout propagates across the driver.
- Context allocation returns a wrapper object rather than the raw DMA context, so callers must respect the expected `struct crypto_ctx_hdr` contract from other Nitrox headers.
- Backlog work is canceled during cleanup, so teardown ordering relative to in-flight requests matters.

## Test/Build Signals
- Build signal: this file must link with backlog/tasklet/request-manager infrastructure.
- Runtime signal: successful driver bring-up depends on coherent queue allocation and context-pool creation; failures here prevent the rest of Nitrox initialization from proceeding.

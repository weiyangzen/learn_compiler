# Research: sources/linux/drivers/crypto/mxs-dcp.c

## Purpose
Implements the Freescale i.MX23/i.MX28 Data Co-Processor driver as a Linux crypto provider. It exposes AES-128 ECB/CBC skcipher variants, PAES key-reference variants, and SHA1/SHA256 ahash support on top of the DCP DMA engine.

## Important APIs/Data Structures
- `struct dcp`: device-global state, MMIO base, coherent bounce buffers, completions, queues, threads, clock, and capability bits.
- `struct dcp_async_ctx`: per-transform context for AES or SHA state, including fallback skcipher, key material, and hash session state.
- `struct dcp_dma_desc`: hardware DMA descriptor programmed into DCP channel registers.
- `mxs_dcp_start_dma()`: maps the descriptor, starts a channel, waits for completion, and checks channel status.
- `mxs_dcp_run_aes()` / `mxs_dcp_run_sha()`: populate the descriptor and coherent buffers for cipher or hash operations.
- `dcp_aes_algs[]`, `dcp_sha1_alg`, `dcp_sha256_alg`: crypto API registrations.

## Control Flow
- `mxs_dcp_probe()` maps registers, requests IRQs, resets/configures the block, allocates aligned coherent buffers, starts one AES worker thread and one SHA worker thread, then registers algorithms according to hardware capability bits.
- AES requests go through enqueue helpers such as `mxs_dcp_aes_cbc_encrypt()`, land in `dcp_chan_thread_aes()`, and are either executed by hardware or passed to the software fallback when key size/hardware constraints do not match.
- SHA requests are staged by `dcp_sha_update_fx()`, processed by `dcp_chan_thread_sha()`, copied into a fixed bounce buffer by `dcp_sha_req_to_buf()`, and finalized by `mxs_dcp_run_sha()`.
- `mxs_dcp_irq()` acknowledges per-channel interrupts and completes the waiting DMA transaction.

## Dependencies
- Linux crypto internals: `crypto/internal/skcipher.h`, `crypto/internal/hash.h`.
- DMA and platform infrastructure: `dma-mapping`, `platform_device`, `clk`, `stmp_reset_block`.
- SoC DCP definitions from `<soc/fsl/dcp.h>`.

## Integration Points
- Registers as platform driver `mxs-dcp` with OF matches `fsl,imx23-dcp` and `fsl,imx28-dcp`.
- Publishes crypto algorithms named `ecb(aes)`, `cbc(aes)`, `ecb(paes)`, `cbc(paes)`, `sha1`, and `sha256`.
- Uses in-kernel skcipher fallback for unsupported AES key sizes.

## Risks
- Driver is singleton via `global_sdcp`; multiple devices are rejected.
- Hashing uses a shared fixed-size bounce buffer and worker-thread serialization, so concurrency or large-message handling depends on queueing rather than parallel hardware contexts.
- Timeout/error handling is hardware-status driven; DMA map/unmap and completion paths are easy regression points.
- AES hardware only supports AES-128 directly; larger keys silently shift to fallback software.

## Test/Build Signals
- Built as a platform crypto driver and registered with `module_platform_driver(mxs_dcp_driver)`.
- Probe success depends on IRQs, MMIO mapping, optional clock enablement, and hardware reset succeeding.
- Algorithm availability is gated by `MXS_DCP_CAPABILITY1_*` bits rather than unconditional registration.
- No file-local selftests; validation signal is successful probe plus crypto API registration/unregistration paths.

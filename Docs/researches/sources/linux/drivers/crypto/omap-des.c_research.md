# Research: sources/linux/drivers/crypto/omap-des.c

## Purpose
Implements the OMAP hardware-accelerated DES and 3DES skcipher driver. It binds the crypto engine queue to OMAP DES registers, handles DMA or PIO transfers, and registers ECB/CBC DES and 3DES algorithms.

## Important APIs/Data Structures
- Core device/context types:
  - `struct omap_des_dev`: active hardware instance with MMIO base, request state, engine, DMA channels, and alignment scratch SGs.
  - `struct omap_des_ctx`: key material, key length, cached device pointer.
  - `struct omap_des_reqctx`: per-request mode bits.
  - `struct omap_des_pdata`: SoC register offsets, DMA trigger callback, revision masks, and algorithm tables.
- Request path functions:
  - `omap_des_crypt()`, `omap_des_crypt_req()`, `omap_des_prepare_req()`
  - `omap_des_write_ctrl()`, `omap_des_crypt_dma_start()`, `omap_des_crypt_dma_stop()`
- Completion path:
  - `omap_des_dma_out_callback()`, `omap_des_done_task()`, `omap_des_finish_req()`
- Registration/probe path:
  - `omap_des_probe()`, `omap_des_remove()`, `omap_des_irq()`

## Control Flow
- User crypto requests enter via `omap_des_ecb_*()` or `omap_des_cbc_*()`, which call `omap_des_crypt()` with mode flags.
- `omap_des_crypt()` validates length and queues the request into the crypto engine through `omap_des_handle_queue()`.
- The engine callback `omap_des_crypt_req()` locates a device, prepares SGs with `omap_crypto_align_sg()`, sets device/request state, and programs keys/IV/control bits via `omap_des_write_ctrl()`.
- `omap_des_crypt_dma_start()` maps SGs and launches either:
  - DMA mode using `dmaengine_prep_slave_sg()` for RX/TX and SoC `trigger()`;
  - PIO mode if DMA channels are unavailable, relying on `omap_des_irq()` to push/pull one block at a time.
- Completion lands in `omap_des_dma_out_callback()` or the final IRQ case, both scheduling `done_task`.
- `omap_des_done_task()` unmaps DMA, cleans temporary SGs, copies back buffered output, updates CBC IV from hardware, and finalizes the engine request.

## Dependencies
- Uses the crypto engine framework, skcipher API, DMAengine, PM runtime, platform bus, and `omap-crypto.c` SG helpers.
- DES key validation depends on `verify_skcipher_des_key()` and `verify_skcipher_des3_key()`.
- Device-tree match data provides the `omap_des_pdata` instance for OMAP4.

## Integration Points
- Registers four `skcipher_engine_alg` instances: `ecb(des)`, `cbc(des)`, `ecb(des3_ede)`, and `cbc(des3_ede)`.
- Integrates with runtime PM for clocks/power and with DMA/IRQ resources from the platform device.
- Shares common SG alignment and cleanup logic via `omap-crypto.h`.

## Risks
- PIO fallback is block-by-block and uses `BUG_ON()` on SG invariants, so malformed request state can hard-crash rather than fail gracefully.
- The driver picks the first available device in a global list, which is simple but not topology-aware.
- DMA mapping errors on one direction do not immediately roll back the earlier successful map until later cleanup branches.
- No software fallback for unsupported hardware constraints beyond SG copying; unsupported key/layout edge cases return errors.

## Test/Build Signals
- Build signal is successful registration of the four skcipher algorithms during probe.
- Runtime probe logs the hardware revision from `DES_REG_REV`.
- Functional signal includes correct CBC IV chaining and operation in both DMA and IRQ-driven PIO modes.

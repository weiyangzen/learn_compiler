# Research: sources/linux/drivers/crypto/hifn_795x.c

## Purpose
Implements the full Linux PCI driver for HIFN 7955/7956 crypto accelerator cards. The file owns device discovery, MMIO and DMA ring setup, interrupt/tasklet handling, optional hardware RNG registration, and asynchronous skcipher offload for AES, DES, and 3DES ECB/CBC operations.

## Important APIs/Data Structures
- `struct hifn_device`: top-level device state holding PCI resources, BAR mappings, coherent descriptor memory, request queue, in-flight request slots, tasklet/work items, and optional RNG state.
- `struct hifn_dma`: the four descriptor rings (`cmdr`, `srcr`, `dstr`, `resr`) plus per-command command/result buffers and producer/consumer indices.
- `struct hifn_context` and `struct hifn_request_context`: per-transform key material and per-request mode/op/IV/scatter-walk state.
- `hifn_setup_dma()`, `hifn_setup_session()`, `hifn_handle_req()`: convert a `skcipher_request` into command/source/destination/result descriptors and submit it to hardware or queue it in software.
- `hifn_interrupt()`, `hifn_tasklet_callback()`, `hifn_clear_rings()`: completion pipeline that acknowledges DMA/engine interrupts, drains finished descriptors, copies back misaligned destinations when needed, completes crypto requests, and restarts queued work.
- `hifn_probe()` / `hifn_remove()`: PCI lifecycle entry points.
- `hifn_register_alg()` and `hifn_register_rng()`: register exported crypto algorithms and optional `hwrng`.

## Control Flow
Module init validates the `hifn_pll_ref` module parameter and registers the PCI driver. Probe enables the PCI device, requests BARs, maps the three register windows, allocates coherent DMA memory for descriptor rings, requests the shared IRQ, resets and initializes the chip, optionally enables the RNG, registers the skcipher algorithms, and starts a delayed work item that monitors liveness.

Crypto requests enter through algorithm wrappers such as `hifn_encrypt_aes_cbc()`, which fill `struct hifn_request_context` and call `hifn_handle_req()`. If there is ring capacity, `hifn_setup_session()` validates alignment, builds a temporary scatterlist cache for misaligned destinations, and programs command/source/result/destination descriptors via `hifn_setup_dma()`. If the hardware queue is full, the request is enqueued on `dev->queue`.

Completions come from `hifn_interrupt()`, which acknowledges DMA status, handles overflow/abort recovery, and schedules the tasklet. The tasklet drains completed result descriptors in `hifn_clear_rings()`, runs `hifn_process_ready()` for each finished `skcipher_request`, and then feeds more queued requests through `hifn_process_queue()`. A delayed work item watches for stalled forward progress and performs a device reset/restart if completions stop advancing while requests remain in flight.

## Dependencies
- Linux PCI, DMA mapping, IRQ, workqueue, tasklet, scatterlist, and crypto subsystems.
- `crypto/internal/skcipher.h` and DES key validation helpers from `crypto/internal/des.h`.
- Optional hardware RNG support through `linux/hw_random.h` and `CONFIG_CRYPTO_DEV_HIFN_795X_RNG`.
- Register layout and DMA format are encoded locally in this file rather than split into a separate header.

## Integration Points
- Registers kernel-only asynchronous skcipher implementations whose names come from `hifn_alg_templates[]`; `hifn_init_tfm()` binds each transform instance to the owning `struct hifn_device`.
- Uses the generic Linux crypto request queue to absorb backpressure when descriptor rings are full.
- Exposes a hardware RNG through the kernel `hwrng` framework when built with RNG support.
- Hooks into PCI hotplug/remove through the standard `struct pci_driver` table and module init/exit.

## Risks
- The driver maintains four descriptor rings plus parallel software bookkeeping counters; any producer/consumer mismatch can wedge the device or corrupt request completion ordering.
- Recovery is aggressive: timeout detection in the delayed work item can fail all in-flight requests with `-ENODEV` and fully reset the engine.
- Misaligned destination handling depends on temporary scatterlist caching and explicit copy-back in `hifn_process_ready()`, which makes correctness sensitive to edge cases in segment accounting.
- The device only uses 32-bit DMA addresses and tightly couples queue depth to page-count based request sizing, so larger architectural changes elsewhere could break assumptions.

## Test/Build Signals
- Build success requires PCI, DMA, skcipher, and optional hwrng APIs to resolve cleanly.
- Runtime signals include successful PCI probe logs, registered `hifn*` skcipher algorithms in `/proc/crypto`, and steady growth of `dev->success` instead of repeated reset cycles.
- Failure signals include probe-time resource errors, interrupt warnings about ring overflow/abort, or delayed-work resets caused by stalled completions.

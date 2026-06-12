# Research: sources/linux/drivers/crypto/inside-secure/safexcel.c

## Purpose
- Implements the top-level SafeXcel EIP97/EIP197 driver core: hardware probing, capability discovery, firmware loading, TRC/cache initialization, ring/IRQ setup, request dequeueing, result handling, algorithm registration, and PCI/platform integration.
- Serves as the orchestration layer for a much larger algorithm family than EIP93, with ring-based batching and per-request callbacks supplied by algorithm-specific modules.

## Important APIs/Data Structures
- `safexcel_probe_generic()` is the central initialization routine shared by PCI and platform probes; it identifies EIP97 vs EIP197, configures endianness, validates sub-block presence, sizes rings, allocates interrupts/workqueues, initializes hardware, and registers algorithms.
- `safexcel_dequeue()` is the command-submission scheduler for one ring; it pulls requests from the Crypto API queue, invokes the per-context `send()` callback, batches descriptor counts, and notifies hardware.
- `safexcel_handle_result_descriptor()` drains completed result packets for one ring, resolves the pending `crypto_async_request`, and delegates per-request completion parsing to the algorithm context's `handle_result()` callback.
- `eip197_trc_cache_*()` and `eip197_load_firmwares()` handle EIP197-specific context-record cache sizing and microcode loading for ICE-enabled devices.
- `safexcel_register_algorithms()` and `safexcel_unregister_algorithms()` manage the global `safexcel_algs[]` inventory against the hardware algorithm bitmask.

## Control Flow
- Probe starts by allocating `struct safexcel_crypto_priv`, mapping IO resources, enabling clocks or PCI bus mastering, and calling `safexcel_probe_generic()`.
- `safexcel_probe_generic()` probes HIA/global version registers to distinguish EIP97 from EIP197 and correct endianness if the initial read was byte-swapped, then validates EIP206/EIP96 presence and derives hardware width, FIFO size, PE count, ring count, and algorithm flags.
- It allocates descriptor rings and one workqueue plus threaded IRQ per ring, initializes `priv->config` sizing through `safexcel_configure()`, and runs `safexcel_hw_init()` to program DMA engines, descriptor rings, TRC state, and optional firmware.
- At runtime, queued requests sit in per-ring `crypto_queue` instances until `safexcel_dequeue()` calls each context's `send()` callback; descriptor counts are coalesced and pushed to hardware via RDR/CDR prepared counters.
- Threaded ring IRQs call `safexcel_handle_result_descriptor()` to run each context's `handle_result()` callback, acknowledge processed result descriptors, update per-ring request accounting, and queue more work so submission keeps flowing.

## Dependencies
- Depends on Linux platform-driver and PCI-driver frameworks, firmware loading, DMA APIs, workqueues, threaded IRQs, clocks, and the Crypto API.
- Uses the large contract surface in `safexcel.h` for register macros, ring/context structures, descriptor types, and per-algorithm callback signatures.
- Relies on helper implementations declared in `safexcel.h` but provided elsewhere in the SafeXcel driver family, such as ring descriptor allocation and command/result descriptor builders.

## Integration Points
- Integrates both platform OF devices and Xilinx-based PCI development boards, including firmware path selection and optional MSI identity-map setup.
- Exposes the driver as both a platform driver (`crypto-safexcel`) and a PCI driver with the same logical backend.
- Acts as the central dispatcher for all SafeXcel algorithms declared in `safexcel.h`, but only registers those whose required algorithm bits are present in `priv->hwconfig.algo_flags`.
- Per-request behavior is delegated through `struct safexcel_context` callbacks, making this file the generic transport/runtime shell around algorithm-specific send and result handlers.

## Risks
- The file is highly stateful and hardware-version-dependent; endianness correction, TRC mode selection, and firmware fallback paths all branch on subtle probe results.
- `safexcel_dequeue()` saves a partially handled request/backlog pair when resources are exhausted; correctness depends on later dequeues resuming that exact state without losing batching/accounting.
- Result handling assumes algorithm callbacks return consistent descriptor-consumption counts; a mismatch between `send()` and `handle_result()` semantics would desynchronize ring accounting.
- The algorithm inventory is global and large, so registration failures can partially expose the driver unless the cleanup path stays perfectly aligned with the same capability filtering logic.

## Test/Build Signals
- Build-time signals include both `module_init/module_exit` and dual PCI/platform registration, showing this file is the driver entry point rather than an internal helper.
- Runtime probe logs print detected hardware versions and capabilities, which is the main observability path for successful identification.
- Firmware load success, threaded ring IRQs firing, and successful algorithm registration are the key runtime signs that the driver reached a usable state.

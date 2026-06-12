# Research: sources/linux/drivers/crypto/atmel-tdes.c

## Purpose
This file implements an Atmel platform driver that exposes DES and 3DES hardware acceleration through the Linux kernel `skcipher` API. It supports ECB and CBC modes, manages a single hardware instance via a global device list, and drives transfers either through generic DMA engine channels or the older PDC-style register interface depending on detected hardware capability.

## Important APIs/Data Structures
- `struct atmel_tdes_dev`: per-device state, including mapped registers, clock, IRQ, crypto queue, tasklets, scatterlist progress, DMA channels, bounce buffers, and capability flags.
- `struct atmel_tdes_ctx`: per-transform key material, owning device pointer, key length, flags, and effective block size.
- `struct atmel_tdes_reqctx`: per-request mode bits and saved trailing ciphertext block for CBC decrypt IV handling.
- `atmel_tdes_handle_queue()`: core async queue dispatcher for `skcipher_request` objects.
- `atmel_tdes_write_ctrl()`: programs mode register, keys, and IV into hardware after enabling the clock.
- `atmel_tdes_crypt_start()`: chooses direct SG DMA vs bounce-buffered transfer and kicks the engine.
- `atmel_tdes_done_task()`: completion-side state machine that drains one chunk, advances SG state, and starts the next chunk if needed.
- `tdes_algs[]`: the four registered algorithms: `ecb(des)`, `cbc(des)`, `ecb(des3_ede)`, and `cbc(des3_ede)`.

## Control Flow
- Probe allocates `struct atmel_tdes_dev`, maps MMIO, requests IRQ, acquires the functional clock, reads hardware version, derives capabilities, allocates bounce buffers, optionally acquires DMA channels, adds the device to the global list, and registers the skcipher algorithms.
- Transform initialization (`atmel_tdes_init_tfm`) binds each crypto transform to the first registered device and reserves request context space.
- Request entry points (`atmel_tdes_ecb_*`, `atmel_tdes_cbc_*`) validate block alignment, snapshot the last ciphertext block for CBC decrypt, then enqueue work through `atmel_tdes_handle_queue()`.
- Queue handling marks the device busy, binds the current request, copies request mode bits into device flags, programs hardware state, and starts the first chunk.
- Data movement uses a fast path when source and destination SG entries are aligned and one-entry DMA mapping is possible; otherwise it copies through page-sized bounce buffers with `atmel_tdes_sg_copy()`.
- IRQ or DMA callback schedules `done_task`; completion stops the transfer, copies output back if bounce buffers were used, advances SG pointers for remaining data, and either launches the next chunk or finishes the request.
- Finish logic disables the clock, clears `BUSY`, updates the request IV for CBC mode, and completes the async crypto request.
- Remove unregisters the algorithms, kills tasklets, releases DMA channels if present, and frees bounce-buffer resources.

## Dependencies
- Linux crypto internals: `crypto/internal/skcipher.h`, `crypto/internal/des.h`, `crypto/algapi.h`, `crypto/scatterwalk.h`.
- Platform driver infrastructure: `platform_device`, `devm_*` resource helpers, OF match table, shared IRQ handling.
- Clock and DMA subsystems: `clk_prepare_enable`, `dma_request_chan`, `dmaengine_prep_slave_sg`, `dma_map_single`, `dma_map_sg`.
- Register definitions from local header `atmel-tdes-regs.h`.

## Integration Points
- Registers kernel crypto algorithms under Atmel-specific driver names such as `atmel-cbc-tdes`.
- Matches DT compatible `atmel,at91sam9g46-tdes`.
- Integrates with DMA engine using `"tx"` and `"rx"` named channels when hardware version indicates DMA support.
- Uses the Linux async crypto queue/backlog contract, so upper layers can submit multiple requests and receive `-EINPROGRESS` backlog notifications.

## Risks
- `atmel_tdes_dev_alloc()` always returns the first device from the global list, so the file effectively assumes one usable TDES instance per SoC even though the code is list-based.
- The fast path maps only one SG entry at a time; large fragmented requests depend on the chunk-restart logic being correct across repeated completions.
- CBC IV maintenance is split between request submission and completion, which is easy to break if new modes are added.
- Bounce-buffer mode relies on exact SG copy accounting; partial-copy mismatches are treated as `-EINVAL` after hardware work has already run.
- Capability detection is keyed off major version bits only, so unknown hardware revisions fall back to minimum assumptions and may lose features.

## Test/Build Signals
- This file is self-registering via `module_platform_driver(atmel_tdes_driver)`, so build success requires platform-driver and crypto-skcipher integration to compile cleanly.
- Successful probe logs the hardware version and, when applicable, the chosen DMA channel names, which are the main runtime signals visible in this file.
- There are no in-file unit tests; validation is implied through kernel crypto algorithm registration and whatever generic skcipher test vectors exercise the registered names.

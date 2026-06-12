# Research: sources/linux/drivers/crypto/gemini/sl3516-ce-cipher.c

## Purpose
This file implements the SL3516 crypto engine's AES skcipher support, currently limited to ECB mode. It decides whether a request can be offloaded, maps scatterlists into the driver's descriptor-oriented request context, submits work through `crypto_engine`, and falls back to a software skcipher when the hardware constraints are not satisfied.

## Important APIs/Data Structures
- `sl3516_ce_need_fallback()`: validates request alignment, block multiple, SG counts, and source/destination shape.
- `struct sl3516_ce_cipher_req_ctx`: per-request SG maps, operation direction, control-packet metadata, and embedded fallback request.
- `struct sl3516_ce_cipher_tfm_ctx`: per-transform key material, engine pointer, and fallback skcipher.
- `sl3516_ce_cipher()`: main hardware-preparation path building SG metadata and control packet contents before calling `sl3516_ce_run_task()`.
- `sl3516_ce_cipher_fallback()`: forwards the request to the software fallback transform.
- `sl3516_ce_handle_cipher_request()`: `crypto_engine` callback that executes one queued request and finalizes it.
- Entry points `sl3516_ce_skencrypt()`, `sl3516_ce_skdecrypt()`, `sl3516_ce_cipher_init()`, `sl3516_ce_cipher_exit()`, and `sl3516_ce_aes_setkey()`.

## Control Flow
- Encrypt/decrypt entry points zero the request context, record direction, run the fallback eligibility checks, and either call the fallback immediately or queue the request into the shared `crypto_engine`.
- The engine callback `sl3516_ce_handle_cipher_request()` calls `sl3516_ce_cipher()` and then finalizes the skcipher request in softirq-disabled context.
- `sl3516_ce_cipher()` DMA-maps source and destination SGs, copies DMA addresses and lengths into the request context arrays, populates an ECB control packet in coherent memory, and invokes `sl3516_ce_run_task()` from the core file.
- After task completion, it unmaps all SGs and returns the status.
- Transform init allocates a fallback skcipher with the same algorithm name, sizes the request context large enough for the embedded fallback request, and runtime-resumes the device. Exit frees key material and fallback state and releases the runtime PM reference.
- Setkey validates 128/192/256-bit AES keys, duplicates the key into DMA-safe memory, and pushes the same key into the fallback transform.

## Dependencies
- Depends on `sl3516-ce.h` for device state, descriptor limits, control packet layouts, and exported core/RNG interfaces.
- Uses `crypto/engine.h` and the skcipher internal API for asynchronous request handling and fallback setup.
- Relies on DMA mapping APIs and on `sl3516_ce_run_task()` in `sl3516-ce-core.c` to actually drive the hardware.

## Integration Points
- Implements the algorithm logic behind the `ecb(aes)` registration declared in `sl3516-ce-core.c`.
- Shares fallback counters and request statistics stored in `struct sl3516_ce_dev`.
- Ties into runtime PM so hardware is powered only while one or more transforms exist or requests run.

## Risks
- The hardware path accepts only tightly constrained requests: 16-byte multiples, aligned SG offsets, limited descriptor counts, and matching source/destination segment lengths. Many real workloads may fallback.
- ECB is the only supported mode in this file, so its usefulness is intentionally narrow.
- The code trusts `sl3516_ce_run_task()` to serialize descriptor usage correctly; any concurrent misuse of the shared descriptor ring would be damaging.
- `pm_runtime_get_sync()` error handling in init is important because the transform keeps a device power reference across its lifetime.

## Test/Build Signals
- Build signal: requires crypto engine, skcipher internals, DMA APIs, and the shared SL3516 header definitions.
- Runtime signal: logs fallback transform selection during init and invalid SG counts or lengths during request preparation.
- Debugfs counters in the core file provide indirect signals for fallback frequency, request counts, and IRQ activity.

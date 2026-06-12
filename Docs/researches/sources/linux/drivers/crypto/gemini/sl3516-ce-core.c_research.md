# Research: sources/linux/drivers/crypto/gemini/sl3516-ce-core.c

## Purpose
This file is the SL3516 crypto engine core driver. It probes the platform device, allocates coherent descriptor rings and control buffers, manages runtime power, handles DMA completion interrupts, starts the `crypto_engine`, registers the AES skcipher and RNG frontends, and exposes optional debugfs statistics.

## Important APIs/Data Structures
- `struct sl3516_ce_dev`: master device state containing MMIO base, clocks/reset, shared descriptor rings, control buffer, crypto engine, completion, RNG state, and debug statistics.
- `sl3516_ce_desc_init()` / `sl3516_ce_free_descs()`: allocate and free coherent TX/RX descriptor rings and the control packet buffer.
- `sl3516_ce_run_task()`: fills RX and TX descriptors from a prepared request context, starts DMA, waits for completion, and checks hardware status.
- `ce_irq_handler()`: acknowledges DMA interrupts, records errors/statistics, and completes the currently running request.
- Algorithm registration helpers `sl3516_ce_register_algs()` and `sl3516_ce_unregister_algs()`.
- Runtime PM hooks `sl3516_ce_pm_suspend()` and `sl3516_ce_pm_resume()`.
- Platform lifecycle hooks `sl3516_ce_probe()` and `sl3516_ce_remove()`.
- Static algorithm table `ce_algs[]` describing the single `ecb(aes)` crypto-engine skcipher registration.

## Control Flow
- Probe allocates `sl3516_ce_dev`, maps MMIO, requests the IRQ, resolves reset/clock resources, allocates coherent descriptors, initializes runtime PM, allocates and starts a `crypto_engine`, registers the skcipher algorithms, and registers the hwrng frontend.
- After a temporary runtime resume, probe reads IP block and DMA IDs for informational logging, then returns the device to suspended state.
- A cipher request path in `sl3516-ce-cipher.c` prepares request metadata and calls `sl3516_ce_run_task()`.
- `sl3516_ce_run_task()` resets the completion, loads RX descriptors first, then for each source SG writes a control descriptor followed by a data descriptor, starts TX and RX DMA, waits up to 5 seconds, and fails on timeout or nonzero IPSEC status.
- The IRQ handler reads and clears DMA status, reports bus/protocol errors, increments TX/RX IRQ counters, and signals completion when RX EOF arrives.
- Remove unregisters RNG and skcipher frontends, shuts down the crypto engine, disables runtime PM, frees coherent memory, and removes debugfs.

## Dependencies
- Depends on `sl3516-ce.h` for descriptor layout, device state, constants, and exported cipher/RNG interfaces.
- Uses `crypto/engine.h`, skcipher internals, hw_random internals, platform/clock/reset APIs, IRQ APIs, DMA coherent allocation, runtime PM, and optional debugfs.
- Integrates with `sl3516-ce-cipher.c` and `sl3516-ce-rng.c`.

## Integration Points
- Owns the single shared hardware context used by both the AES skcipher frontend and the RNG frontend.
- Registers the `ecb(aes)` offload implementation via `crypto_engine_register_skcipher()`.
- Exposes debugfs statistics that summarize request counts, fallback reasons, RNG usage, and IRQ activity.
- Runtime PM policy is transform-driven: the device is active while transforms or RNG reads need it and otherwise suspended.

## Risks
- Descriptor rings are global shared state with fixed small size (`MAXDESC = 6`), so the driver design assumes serialized request execution through `crypto_engine`.
- Completion handling assumes RX EOF indicates request completion; if the hardware interrupt pattern differs, requests may time out.
- Error reporting is mostly log-based. The driver does not appear to reset hardware automatically on DMA/IPSEC error conditions.
- Power-management sequencing must keep reset and clock control aligned with descriptor and request usage.

## Test/Build Signals
- Build signal: the platform driver, crypto engine, and hw_random registrations all need to compile and link together through `sl3516-ce.o`.
- Runtime signal: probe logs device and DMA revision IDs; failure at any registration stage unwinds resources explicitly.
- Debugfs `sl3516/stats` provides direct operational signals for IRQs, requests, RNG reads, and fallback causes.

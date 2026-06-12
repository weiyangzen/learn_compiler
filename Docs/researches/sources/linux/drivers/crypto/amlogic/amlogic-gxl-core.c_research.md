# Research: sources/linux/drivers/crypto/amlogic/amlogic-gxl-core.c

## Purpose
Provides the platform-driver, IRQ, flow-allocation, and algorithm-registration layer for the Amlogic GXL crypto engine. It owns the two flow-specific crypto-engine instances and the DMA-coherent descriptor memory consumed by cipher requests.

## Important APIs/Data Structures
- `meson_irq_handler()`: per-flow IRQ completion logic that acknowledges the interrupt source and completes the associated flow.
- `struct meson_alg_template mc_algs[]`: static registration table for AES CBC and ECB skcipher algorithms.
- `meson_allocate_chanlist()`: allocates per-flow `crypto_engine` objects and `MAXDESC` descriptor arrays.
- `meson_register_algs()` / `meson_unregister_algs()`: Crypto API exposure.
- `meson_crypto_probe()` / `meson_crypto_remove()`: platform lifetime.

## Control Flow
Probe allocates `struct meson_dev`, maps registers, acquires the `blkmv` clock, requests one IRQ per flow, enables the clock, allocates per-flow crypto engines and descriptor memory, and registers the AES algorithms. Runtime cipher requests are then queued onto a chosen flow and complete through `meson_irq_handler()`, which identifies the flow by matching the IRQ number, clears the hardware status bits, marks the flow as done, and wakes the waiting request path. Remove undoes debugfs state, unregisters algorithms, frees flows, and disables the clock.

## Dependencies
Uses the platform bus, MMIO, clock framework, Linux Crypto Engine helpers, DMA-coherent allocation, and the shared definitions in `amlogic-gxl.h`. It depends on the cipher file to do all actual request formatting.

## Integration Points
- Supplies the flow engines and descriptor buffers used by `amlogic-gxl-cipher.c`.
- Creates the optional debugfs stats file described by Amlogic Kconfig.
- The DT compatible string `amlogic,gxl-crypto` is the entry point from hardware description to driver binding.

## Risks
The IRQ handler acknowledges based on a small register window indexed by flow number; if the register layout assumption changes, completions fail as timeouts. There is no runtime PM in this driver, so clock enable/disable happens only at probe/remove scope. Because the flow descriptor arrays are fixed-size, future feature expansion would need careful review of `MAXDESC` and fallback screening.

## Test/Build Signals
Probe success, IRQ requests, and algorithm registration are the main bring-up signals. Debugfs counters provide quick confirmation that flows are being exercised. Because only AES ECB/CBC are registered, successful exposure of exactly those two algorithms is also a useful correctness check.

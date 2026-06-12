# Research: sources/linux/drivers/crypto/xilinx/xilinx-trng.c

## Purpose
Implements the AMD/Xilinx Versal true random number generator driver, exposing the hardware through both the Linux crypto RNG API (`stdrng`) and the kernel `hwrng` interface.

## Important APIs/data structures
- `struct xilinx_rng`: device-wide MMIO base, scratchpad buffer, AES DF key material, mutex, and `hwrng` object.
- `xtrng_reseed_internal()`: core entropy-collection and derivation-function reseed path.
- `xtrng_random_bytes_generate()`: starts PRNG generation, collects data, and immediately reseeds.
- `xtrng_trng_generate()` and `xtrng_hwrng_trng_read()`: crypto API and hwrng entry points.
- `xtrng_probe()` / `xtrng_remove()`: platform lifecycle.

## Control flow
Probe maps registers, allocates DF scratch state, hard-resets the engine, performs an initial reseed, registers a crypto RNG algorithm, then registers the hwrng interface. Runtime generation serializes through `rng->lock`, enables entropy collection, reads generated blocks from the core output FIFO, and reseeds internal state using SP800-90A CTR derivation helpers before returning bytes. Remove unregisters both front-ends, clears seed/personalization registers, and holds the hardware in reset.

## Dependencies
- Platform bus with OF match `xlnx,versal-trng`.
- Xilinx firmware headers, though this file mainly uses direct MMIO.
- Linux crypto RNG and DRBG derivation-function helpers.
- `hwrng` subsystem and mutex/MMIO/polling APIs.

## Integration points
- Registers `stdrng` under the crypto API with driver name `xilinx-trng`.
- Also integrates with `/dev/hwrng` style consumers via `hwrng_register()`.
- Uses a process-global `xilinx_rng_dev` pointer for transform initialization.

## Risks
- Singleton global state means the file is effectively written for one active instance.
- Entropy collection, derivation, and reseed are tightly coupled; failures in the reseed path turn random generation failures into hard errors.
- The driver manually handles sensitive buffers and register clearing, so cleanup correctness matters for key/seed hygiene.

## Test/build signals
- Runtime signal is successful probe followed by both crypto RNG and hwrng registration.
- Functional validation is whether `generate` and `read` paths return requested bytes without reseed failures.
- No selftests are embedded in the file.

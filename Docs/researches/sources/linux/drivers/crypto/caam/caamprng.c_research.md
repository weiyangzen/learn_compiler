# Research: sources/linux/drivers/crypto/caam/caamprng.c

## Purpose
This file exposes the CAAM hardware random generator through the Linux crypto RNG API as the `"stdrng"` algorithm with driver name `"prng-caam"`. It provides a synchronous wrapper around CAAM job ring execution for two operations: generate random bytes and reseed the hardware PRNG.

## Important APIs/Data Structures
- `struct caam_prng_ctx`: minimal per-request completion state with `err` and `done`.
- `struct caam_prng_alg`: wraps `struct rng_alg` plus a `registered` flag.
- `caam_prng_generate()`: allocates a job ring, DMA-maps a temporary buffer, submits a descriptor, waits for completion, and copies bytes to the caller buffer.
- `caam_prng_seed()`: issues a reseed descriptor; intentionally rejects non-zero seed lengths because CAAM reseeding is hardware-driven.
- `caam_prng_register()` / `caam_prng_unregister()`: lifecycle hooks used from job-ring/controller initialization.

## Control Flow
`caam_prng_register()` first checks whether an RNG block exists by reading version/feature registers through `struct caam_drv_private`. If present, it registers a single global `rng_alg`. Runtime requests enter either `caam_prng_generate()` or `caam_prng_seed()`, both of which allocate a job ring via `caam_jr_alloc()`, build a short descriptor with helpers from `desc_constr.h`, enqueue it with `caam_jr_enqueue()`, and block on a completion if the enqueue succeeds asynchronously. Completion handling is funneled through `caam_prng_done()`, which translates hardware status with `caam_jr_strstatus()`.

## Dependencies
- Internal CAAM pieces: `intern.h`, `jr.h`, `desc_constr.h`, `regs.h`, `error.h`.
- Kernel crypto RNG framework: `crypto/internal/rng.h`.
- DMA and completion primitives: `dma_map_single()`, `wait_for_completion()`.

## Integration Points
- Registered from the job-ring backend when algorithms are brought up.
- Uses controller-discovered hardware capability data in `struct caam_drv_private`.
- Shares the generic error/status translation path implemented in `error.c`.

## Risks
- Every request allocates memory and a job ring, so hot-path overhead is higher than a persistent context model.
- The DMA mapping uses `dlen` rather than the aligned allocation size; correctness depends on the buffer layout staying compatible with cache requirements.
- This code blocks synchronously on hardware completion, so latency propagates directly to callers.

## Test/Build Signals
- Built only when the PRNG API Kconfig path enables the inline prototypes in `intern.h`.
- Registration logs success/failure through `dev_info()` / `dev_err()`.
- Descriptor dumps are available under debug builds through `print_hex_dump_debug()`.

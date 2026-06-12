# Research: sources/linux/drivers/crypto/caam/caamrng.c

## Purpose
This file integrates CAAM as a Linux `hwrng` provider. Unlike `caamprng.c`, which targets the crypto RNG API, this path serves the hardware random framework and maintains a small asynchronous FIFO to satisfy non-blocking reads.

## Important APIs/Data Structures
- `struct caam_rng_ctx`: owns the `struct hwrng`, job ring handle, two descriptors, work item, and `kfifo`.
- `struct caam_rng_job_ctx`: completion/error handoff for one hardware read.
- `caam_read()`: entry point for the hwrng core; supports blocking and non-blocking modes.
- `caam_rng_read_one()`: common descriptor submission path that always requests `CAAM_RNG_MAX_FIFO_STORE_SIZE` bytes.
- `caam_rng_fill_async()` / `caam_rng_worker()`: refill the FIFO in background work.
- `caam_rng_init()` / `caam_rng_exit()`: devres-managed registration entrypoints used by JR/controller code.

## Control Flow
Probe-time registration starts in `caam_rng_init(struct device *ctrldev)`. It checks whether CAAM reports an RNG instance, opens a devres group, allocates `struct caam_rng_ctx`, fills in `struct hwrng`, and calls `devm_hwrng_register()`. When the hwrng core initializes the instance, `caam_init()` allocates descriptors, the FIFO, a worker, and a CAAM job ring. Blocking reads call `caam_rng_read_one()` directly and wait for completion. Non-blocking reads drain `kfifo`; when empty, they schedule `caam_rng_worker()` to refill it asynchronously. Cleanup flushes the worker, frees the job ring, and releases the FIFO.

## Dependencies
- Internal CAAM services: `jr.h`, `desc_constr.h`, `intern.h`, `regs.h`, `error.h`.
- Kernel hwrng and FIFO infrastructure: `linux/hw_random.h`, `linux/kfifo.h`, workqueues, completions, DMA APIs.

## Integration Points
- The job-ring backend conditionally enables this provider and tears it down during JR suspend/remove.
- Controller capability reads determine whether registration is skipped entirely.
- Optional self-test hooks are compiled under `CONFIG_CRYPTO_DEV_FSL_CAAM_RNG_TEST`.

## Risks
- `caam_rng_read_one()` unconditionally forces the transfer length to 16 bytes, so caller-provided `len` is advisory only; this is intentional but easy to misread.
- Non-blocking consumers may see short reads when the FIFO is empty and refill work has not completed.
- Suspend/remove ordering matters because the file keeps a borrowed job ring handle and scheduled work.

## Test/Build Signals
- Registers through `devm_hwrng_register()` and logs `"registering rng-caam"`.
- Optional built-in self-test exercises wait-mode reads of several lengths.
- Descriptor and byte dumps exist behind debug logging.

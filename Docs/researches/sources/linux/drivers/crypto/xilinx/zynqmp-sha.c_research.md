# Research: sources/linux/drivers/crypto/xilinx/zynqmp-sha.c

## Purpose
Implements SHA3-384 acceleration for ZynqMP through firmware PM calls, while keeping a software fallback transform to support the generic `shash` state machine.

## Important APIs/data structures
- `struct zynqmp_sha_drv_ctx`: contains the registered `shash_alg` plus device pointer.
- `struct zynqmp_sha_tfm_ctx`: per-transform device pointer and fallback `crypto_shash`.
- `__zynqmp_sha_digest()`: hardware offload path for full-buffer digest operations.
- `zynqmp_sha_init()` / `update()` / `finup()`: delegate incremental hashing semantics to the fallback shash implementation.
- Global coherent buffers `ubuf` and `fbuf`, protected by `zynqmp_sha_lock`.

## Control flow
Probe verifies the PM API is available, sets a 32-bit DMA mask, registers the `sha3-384` shash algorithm, and allocates coherent buffers for update and final output. Transform init allocates a fallback shash object matching the algorithm name. Incremental operations (`init`, `update`, `finup`) import/export fallback state only; direct hardware use happens in `digest()`, which serializes through a spinlock, issues `INIT`, repeated `UPDATE`, and `FINAL` PM operations, then copies the digest from the coherent output buffer. Remove frees DMA buffers and unregisters the shash algorithm.

## Dependencies
- Crypto internal hash API and software fallback hash implementation.
- Xilinx ZynqMP PM firmware SHA API.
- Coherent DMA allocation and spinlock-based serialization.

## Integration points
- Registers `sha3-384` with driver name `zynqmp-sha3-384`.
- Uses fallback shash state for non-digest paths, so it plugs into the generic shash contract without reimplementing streaming state management in hardware.

## Risks
- Hardware offload is only used for one-shot `digest()`; streaming callers effectively run through software fallback semantics.
- Global DMA buffers and a single spinlock serialize all hardware digests across all users.
- The implementation depends on fallback descriptor sizing being sufficient, so any mismatch in state-size expectations would break transform initialization.

## Test/build signals
- Runtime signal is successful `crypto_register_shash()` plus DMA buffer allocation during probe.
- Functional signal is correct `sha3-384` digests from the hardware path and valid fallback behavior for incremental calls.
- No embedded tests are present.

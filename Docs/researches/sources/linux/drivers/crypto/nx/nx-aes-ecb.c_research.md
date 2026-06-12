# Research: sources/linux/drivers/crypto/nx/nx-aes-ecb.c

## Purpose
Implements the basic NX-backed AES-ECB skcipher algorithm.

## Important APIs/Data Structures
- `ecb_aes_nx_set_key()`: initializes the NX context, selects property slot by key size, sets `NX_MODE_AES_ECB`, and copies the key into the CPB.
- `ecb_aes_nx_crypt()`: shared encrypt/decrypt loop over scatterlist chunks.
- `struct skcipher_alg nx_ecb_aes_alg`: registration descriptor with `ecb(aes)` naming.

## Control Flow
- `setkey` programs mode and key-size metadata in the CPB.
- Encrypt/decrypt toggle `NX_FDM_ENDE_ENCRYPT`, then repeatedly:
  - compute the remaining bytes,
  - build input/output NX scatterlists through `nx_build_sg_lists()`,
  - call `nx_hcall_sync()`,
  - update operation and byte counters.
- No IV handling is required, so the request path is structurally simpler than CBC/CTR/AEAD.

## Dependencies
- Core NX registration and scatterlist helpers in `nx.c`.
- Power VIO hypervisor interface through `nx_hcall_sync()`.

## Integration Points
- Registered by `nx_register_algs()` when the hardware properties indicate ECB support.
- Exposed as `ecb(aes)` with driver name `ecb-aes-nx`.

## Risks
- ECB is straightforward but depends completely on correct scatterlist trimming and OF-derived data limits from `nx.c`.
- A zero `inlen` or `outlen` after scatterlist construction is treated as `-EINVAL`, so any limit regression in `nx_build_sg_lists()` will surface here quickly.

## Test/Build Signals
- Built into `nx-crypto.o` under encryption support.
- Runtime signal is successful crypto registration for `NX_MODE_AES_ECB` and correct block-aligned request processing.

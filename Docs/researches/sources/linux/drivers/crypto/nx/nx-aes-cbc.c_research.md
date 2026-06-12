# Research: sources/linux/drivers/crypto/nx/nx-aes-cbc.c

## Purpose
Implements the NX-backed AES-CBC skcipher algorithm for the Power Nest accelerator driver.

## Important APIs/Data Structures
- `cbc_aes_nx_set_key()`: initializes the NX context, selects key-size properties, sets hardware mode to `NX_MODE_AES_CBC`, and copies the key into the CPB.
- `cbc_aes_nx_crypt()`: shared encrypt/decrypt path that builds NX scatterlists, issues the hypervisor call, and updates the IV from the returned chaining value.
- `struct skcipher_alg nx_cbc_aes_alg`: algorithm registration descriptor.
- Uses `struct nx_crypto_ctx` and `struct nx_csbcpb`.

## Control Flow
- The crypto API `setkey` path calls `cbc_aes_nx_set_key()`, which chooses one of the 128/192/256-bit property slots and programs the CPB.
- Encrypt/decrypt entry points set the direction flag and loop until `req->cryptlen` is fully processed.
- Each loop iteration asks `nx_build_sg_lists()` to map the current source/destination window into NX scatterlists, then calls `nx_hcall_sync()`.
- On success, the request IV is replaced with `cpb.aes_cbc.cv`, allowing multi-part chaining across calls.

## Dependencies
- Core NX helpers from `nx.c` and hardware layout definitions from `nx_csbcpb.h`.
- Linux skcipher API and Power VIO hypervisor path.

## Integration Points
- Registered by `nx_register_algs()` in `nx.c` when device-tree properties say CBC is supported.
- Exposed to the crypto API as `cbc(aes)` with driver name `cbc-aes-nx`.

## Risks
- Assumes the OF-derived `alg_props` limits are valid; bad `sglen` or `databytelen` would surface as runtime `-EINVAL` or partial processing bugs.
- IV mutation is in-place on the request, so callers relying on the original IV buffer after encryption/decryption need normal skcipher discipline.

## Test/Build Signals
- Built into `nx-crypto.o` when `CONFIG_CRYPTO_DEV_NX_ENCRYPT` is enabled.
- Runtime enablement depends on `nx_check_props()` succeeding for `NX_FC_AES` / `NX_MODE_AES_CBC`.
- No local tests; strongest signal is successful crypto registration and end-to-end CBC requests through the NX backend.

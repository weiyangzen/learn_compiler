# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-aes-xts.c

## Purpose
This file provides AES-XTS support on CCP hardware while handling the engine’s strict unit-size limitations. It uses hardware when possible and falls back to a software `xts(aes)` transform for unsupported lengths or key sizes.

## Important APIs/Data Structures
- Algorithm metadata: `struct ccp_aes_xts_def`, `struct ccp_unit_size_map`, `xts_unit_sizes`.
- Transform methods: `ccp_aes_xts_setkey`, `ccp_aes_xts_crypt`, `ccp_aes_xts_encrypt`, `ccp_aes_xts_decrypt`.
- Lifecycle: `ccp_aes_xts_init_tfm`, `ccp_aes_xts_exit_tfm`, `ccp_aes_xts_complete`.
- Registration: `ccp_register_aes_xts_alg`, `ccp_register_aes_xts_algs`.

## Control Flow
`ccp_aes_xts_setkey` validates the XTS key, records the combined key material for hardware use when supported by device generation, stores half-length in `ctx->u.aes.key_len`, initializes the hardware key scatterlist, and always sets the same key on the fallback software transform.

`ccp_aes_xts_crypt` decides between hardware and fallback. It verifies a key exists and an IV is present, then checks whether the request length exactly matches one of the supported unit sizes (16, 512, 1024, 2048, 4096) and whether the hardware generation supports the requested key size. Unsupported combinations are executed through the fallback `crypto_skcipher_{encrypt,decrypt}` path using an embedded `fallback_req`.

If hardware is usable, the code copies the IV, initializes a CCP XTS command with action, unit size, key SG, IV SG, source, and destination, and enqueues it through the shared crypto queue.

## Dependencies
- Linux skcipher API, XTS verification, scatterwalk utilities, and generic module helpers.
- Shared CCP crypto context and queueing from `ccp-crypto.h`.

## Integration Points
- Registered by `ccp-crypto-main.c` as `xts(aes)`.
- Uses `ccp_version()` to gate hardware support between v3 and v5 devices.
- Depends on a software fallback transform allocated from the kernel crypto API.

## Risks
- Hardware support is narrower than the generic XTS API; callers may silently land on the fallback path depending on request length and key size.
- The implementation assumes supported lengths must equal one exact unit size, not merely be a multiple of it.
- Failure to allocate the fallback transform during tfm init makes the algorithm unavailable even if hardware would handle some cases.

## Test/Build Signals
- Build signals: algorithm is registered with `CRYPTO_ALG_NEED_FALLBACK` and DMA-padded request contexts.
- Runtime signals: unsupported requests are redirected into the fallback transform rather than rejected.
- Validation should cover hardware-eligible lengths, fallback-only lengths, AES-256 XTS on v3 vs v5 devices, and IV preservation after completion.

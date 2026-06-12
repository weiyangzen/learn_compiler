# Research: sources/linux/drivers/crypto/tegra/tegra-se-aes.c

## Purpose
Implements Tegra Security Engine support for AES skcipher modes, AEAD modes (`gcm(aes)`, `ccm(aes)`), and `cmac(aes)` by translating Linux crypto engine requests into host1x command buffers and Security Engine register programming.

## Important APIs/Data Structures
- Context structs: `tegra_aes_ctx`, `tegra_aead_ctx`, and `tegra_cmac_ctx` hold algorithm IDs, keyslot IDs, cached software keys for fallback/reserved-slot cases, and the owning `struct tegra_se`.
- Request structs: `tegra_aes_reqctx`, `tegra_aead_reqctx`, and `tegra_cmac_reqctx` carry DMA buffers, IV/auth data, task flags, and per-request register configuration.
- `tegra_aes_prep_cmd()`, `tegra_gmac_prep_cmd()`, `tegra_gcm_crypt_prep_cmd()`, `tegra_cbcmac_prep_cmd()`, `tegra_ctr_prep_cmd()`, and `tegra_cmac_prep_cmd()`: emit host1x command streams into `se->cmdbuf->addr`.
- `tegra_aes_do_one_req()`, `tegra_gcm_do_one_req()`, `tegra_ccm_do_one_req()`, and `tegra_cmac_do_one_req()`: crypto-engine workers that allocate DMA buffers, submit commands, collect results, and finalize asynchronous requests.
- Registration tables `tegra_aes_algs[]`, `tegra_aead_algs[]`, and `tegra_cmac_algs[]`: define the exported Linux crypto algorithms and bind each to its request worker.
- Key helpers integrate with `tegra-se-key.c` through `tegra_key_submit*()` and invalidation calls.

## Control Flow
- Transform creation runs through `tegra_aes_cra_init()`, `tegra_aead_cra_init()`, or `tegra_cmac_cra_init()`, which size request contexts, resolve the algorithm ID with `se_algname_to_algid()`, and capture the owning `struct tegra_se`.
- `setkey` paths try to load material into hardware keyslots via `tegra_key_submit()`. If immediate programming fails, the code caches the raw key and later uses reserved slots for per-request insertion.
- Skcipher requests call `tegra_aes_encrypt/decrypt()`, which only tag direction and queue the request into `crypto_engine`; `tegra_aes_do_one_req()` then pads non-XTS payloads to a block boundary, copies SG data into a coherent buffer, prepares config/crypto-config words, submits the host1x job, copies ciphertext/plaintext back, updates IV state, and finalizes the request.
- GCM/CCM AEAD requests queue through `tegra_aead_encrypt/decrypt()`. The workers allocate input/output buffers, possibly provision a reserved AES keyslot, then execute staged operations: GCM does optional GMAC, data crypt, final tag generation, and verify-on-decrypt; CCM initializes/normalizes the IV, computes CBC-MAC and CTR passes in encrypt/decrypt-specific order, and marshals tag/ciphertext buffers.
- CMAC requests use task bits (`SHA_INIT`, `SHA_UPDATE`, `SHA_FINAL`, `SHA_FIRST`) to model streaming behavior. `tegra_cmac_do_init()` allocates residue storage and clears result registers, `tegra_cmac_do_update()` processes full blocks while preserving residue, and `tegra_cmac_do_final()` handles the final partial block or zero-length fallback before returning the MAC.
- `tegra_init_aes()` registers all skcipher, AEAD, and CMAC algorithms with the crypto engine layer and installs the AES-specific manifest callback; `tegra_deinit_aes()` unregisters them in reverse.

## Dependencies
- Linux crypto engine framework for queued asynchronous request execution.
- Crypto APIs for skcipher, AEAD, GCM/CCM helpers, CMAC fallback shash allocation, XTS key validation, and SG copy helpers.
- Tegra SE shared definitions from `tegra-se.h`, especially register encodings, algorithm IDs, host1x opcode helpers, and keyslot constants.
- Host1x submission path in `tegra_se_host1x_submit()` from `tegra-se-main.c`.
- Keyslot allocation/invalidation helpers from `tegra-se-key.c`.

## Integration Points
- Exposes `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `xts(aes)`, `gcm(aes)`, `ccm(aes)`, and `cmac(aes)` to the kernel crypto API with Tegra-specific driver names and async priorities.
- Uses reserved keyslots 14 and 15 for request-local key programming when a transform does not own a persistent slot.
- Shares the common `se->cmdbuf` and `se->engine` infrastructure with the hash driver but swaps in the AES manifest function and AES register bank.
- Touches SE result registers directly for CMAC/CCM/GCM stages, so it relies on the platform probe selecting the AES hardware description.

## Risks
- Many request paths stage whole messages in coherent DMA buffers; large AEAD requests can stress memory and every path must free both buffers correctly.
- The code sometimes treats key-programming failure as a signal to cache keys for later reserved-slot use; that is pragmatic, but it means hardware keyslot pressure changes the runtime path significantly.
- AEAD logic is multi-pass and stateful; bugs in IV formatting, residue/tag placement, or auth-size handling can produce ciphertext that looks plausible but fails interoperability.
- There appears to be a cleanup asymmetry in `tegra_ccm_do_one_req()`: the labels free `outbuf` using `inbuf.size` and `inbuf` using `outbuf.size`, which is harmless only if sizes always match.
- CMAC and skcipher workers call into hardware synchronously inside the crypto-engine worker, so host1x timeout behavior directly affects request latency.

## Test/Build Signals
- Build coverage is good because this file references a wide slice of crypto-engine, AEAD, skcipher, and host1x helper APIs.
- Runtime signals include successful registration of the advertised AES/AEAD/CMAC algorithms, interoperability with kernel crypto self-tests, correct IV progression for CBC/CTR, and tag verification failures on negative GCM/CCM tests.
- Host1x submission failures or timeouts surface as request errors from `crypto_finalize_*_request()`.

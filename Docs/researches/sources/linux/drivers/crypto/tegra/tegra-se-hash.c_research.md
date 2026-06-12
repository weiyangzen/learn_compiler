# Research: sources/linux/drivers/crypto/tegra/tegra-se-hash.c

## Purpose
Provides Tegra Security Engine implementations of SHA1/SHA2/SHA3 digests and HMAC-SHA2 variants, with streaming request support, intermediate-state import/export, and software fallback for unsupported HMAC key sizes.

## Important APIs/Data Structures
- `tegra_sha_ctx`: per-transform state with owning `struct tegra_se`, algorithm ID, fallback mode flag, keyslot ID, and optional fallback ahash transform.
- `tegra_sha_reqctx`: per-request state including source SG, coherent buffers for current data, residue, final digest, intermediate hash result image, task flags, and embedded fallback request.
- `tegra_sha_get_config()`: maps `enum se_hash_alg` values to SE register configuration bits.
- `tegra_sha_prep_cmd()`: emits the host1x command sequence for message length registers, optional intermediate state injection, input/output addresses, keyslot selection, and hash start.
- Worker stages `tegra_sha_do_init()`, `tegra_sha_do_update()`, `tegra_sha_do_final()`, and `tegra_sha_do_one_req()`: allocate buffers, preserve residue, stream blocks through hardware, and return the digest.
- Fallback wrappers `tegra_sha_fallback_*()` and `tegra_hmac_fallback_setkey()`: delegate unsupported HMAC cases to a software ahash transform while preserving async callback semantics.
- `tegra_hash_algs[]`: registration table for plain SHA1/SHA2/SHA3 plus HMAC-SHA224/256/384/512.

## Control Flow
- `tegra_sha_cra_init()` binds a transform to `struct tegra_se`, sets the request size, resolves the algorithm ID from the crypto algorithm name, and allocates a fallback transform for HMAC variants that set `alg_base`.
- Streaming API entry points (`tegra_sha_init/update/final/finup/digest`) set task bits and queue work to the crypto engine. If `ctx->fallback` is active, they dispatch directly to the fallback request wrappers instead.
- `tegra_sha_do_init()` initializes software bookkeeping and allocates three coherent buffers: final digest output, residue accumulation, and `intr_res` for the hardware’s intermediate result register image.
- `tegra_sha_do_update()` combines prior residue with new SG data, keeps the final block buffered for `final()`, derives the hardware config, prepares a host1x command with `tegra_sha_prep_cmd()`, submits it, and preserves the updated residue.
- `tegra_sha_prep_cmd()` treats non-final updates specially by inflating `msg_left` by one byte so the hardware does not consider the current buffer final; on later chunks it reinjects the previous intermediate result into hash-result registers.
- `tegra_sha_do_final()` submits the remaining residue as the last buffer, copies the digest out of coherent memory, and frees all allocated buffers; `tegra_sha_do_one_req()` sequences init/update/final steps according to task bits and finalizes the hash request.
- `tegra_hmac_setkey()` attempts to load an HMAC key into a hardware keyslot when the key length matches allowed AES-sized manifests; otherwise it enables `ctx->fallback` and pushes the key into the software fallback transform.
- `tegra_init_hash()` installs the hash-specific manifest callback and registers every entry in `tegra_hash_algs[]`; `tegra_deinit_hash()` unregisters them.

## Dependencies
- Crypto engine and ahash frameworks, including request import/export hooks and async finalization helpers.
- Crypto digest definitions from SHA1/SHA2/SHA3 headers for block sizes and digest sizes.
- Shared Tegra definitions in `tegra-se.h` for SE hash register addresses, keyslot selection bits, task flags, and host1x opcodes.
- Host1x submission provided by `tegra_se_host1x_submit()` in `tegra-se-main.c`.
- Hardware keyslot management in `tegra-se-key.c` for HMAC key insertion and invalidation.

## Integration Points
- Exposes `sha1`, `sha224`, `sha256`, `sha384`, `sha512`, `sha3-224`, `sha3-256`, `sha3-384`, `sha3-512`, and HMAC-SHA224/256/384/512 through the kernel crypto API.
- Supports ahash state export/import by copying the request context or deferring to the software fallback, enabling higher-level users to checkpoint hash state.
- Shares the common crypto engine queue and host1x command buffer infrastructure with the AES driver but uses the hash-specific hardware class and register bank selected in probe.

## Risks
- Buffer lifecycle is intricate because init allocates three coherent buffers and final must release all of them exactly once across success and error paths.
- The fallback model is asymmetric: plain hashes always use hardware, but HMAC may switch to software depending on key shape or keyslot insertion failure, so behavior can differ across deployments.
- The message-length workaround in `tegra_sha_prep_cmd()` is hardware-specific and easy to break if the update/final task semantics are changed.
- Import/export simply memcpy the request context when not in fallback mode; any future addition of transient pointers inside `tegra_sha_reqctx` would make that unsafe.

## Test/Build Signals
- Build failures would quickly surface if host1x, ahash, or Tegra register helpers drift.
- Runtime validation comes from kernel crypto self-tests for SHA/HMAC vectors, multi-update streaming cases, import/export round trips, and negative tests that force the software fallback path.
- Probe-time registration logs and absence of request timeouts from `tegra_se_host1x_submit()` are the main operational signals.

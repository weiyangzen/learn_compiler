# Research: sources/linux/security/keys/trusted-keys/trusted_caam.c

## Purpose
Provides the CAAM trusted-key backend using NXP CAAM blob encapsulation and decapsulation. It can also expose protected-key style payloads tied to hardware.

## Important APIs and Data Structures
- `trusted_key_caam_ops` supplies `.init`, `.seal`, `.unseal`, `.exit`, and non-migratable status.
- `struct caam_blob_info` carries input/output buffers, key modifier `SECURE_KEY`, and optional protected-key metadata.
- `get_pkey_options()` parses `key_enc_algo=%s`.
- `is_key_pkey()` detects a `pk` datablob token.
- Global `blobifier` holds the CAAM blob generator context.

## Control Flow
Initialization calls `caam_blob_gen_init()` and registers `key_type_trusted`. Sealing optionally parses protected-key options, calls `caam_encap_blob()`, records `blob_len`, and for protected keys copies `struct caam_pkey_info` plus the blob into `p->key`. Unsealing either constructs protected-key output directly from the blob or calls `caam_decap_blob()` to recover the plain key.

## Dependencies
Depends on `soc/fsl/caam-blob.h`, trusted-key core types, parser helpers, and `CONFIG_CRYPTO_DEV_FSL_CAAM_BLOB_GEN`.

## Integration Points
Selected by `trusted_core.c` through `trusted_key_caam_ops`. The core passes residual datablob options after `new` or `load`, and reads sealed blobs from `p->blob`.

## Risks
The `get_pkey_options()` error path currently returns `0` from callers when parsing fails, which can make malformed protected-key options look successful. Protected-key mode changes `p->key_len` to include metadata and blob bytes, so consumers must understand that representation. Static assertions protect CAAM blob size assumptions.

## Test/Build Signals
Requires CAAM blob generator support. Functional checks include trusted-key `new` and `load` with normal blobs, `pk` mode, `key_enc_algo` parsing, and teardown through `caam_blob_gen_exit()`.

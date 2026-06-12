# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-aes.c

## Purpose
This file implements the core AES skcipher algorithms for the CCP crypto API front-end, including ECB, CBC, CTR, and RFC3686 CTR variants. It manages key setup, IV handling, request-to-command translation, and algorithm registration based on device version.

## Important APIs/Data Structures
- Completion hooks: `ccp_aes_complete`, `ccp_aes_rfc3686_complete`.
- Key setup: `ccp_aes_setkey`, `ccp_aes_rfc3686_setkey`.
- Request execution: `ccp_aes_crypt`, `ccp_aes_encrypt`, `ccp_aes_decrypt`, `ccp_aes_rfc3686_crypt`.
- Transform init: `ccp_aes_init_tfm`, `ccp_aes_rfc3686_init_tfm`.
- Registration metadata: `struct ccp_aes_def`, `aes_algs[]`, `ccp_register_aes_alg`, `ccp_register_aes_algs`.

## Control Flow
Key setup validates AES-128/192/256 and fills `struct ccp_ctx` with mode, type, key length, key bytes, and a scatterlist pointing at the stored key. RFC3686 setup additionally peels off the nonce suffix and stores it separately.

`ccp_aes_crypt` checks that a key exists, enforces block alignment for ECB/CBC, captures the IV for non-ECB modes, builds a `struct ccp_cmd` targeting the AES engine, and submits it through `ccp_crypto_enqueue_request`. On completion, `ccp_aes_complete` restores the updated IV into the caller’s `req->iv` for chaining modes.

RFC3686 requests synthesize a 16-byte counter block from nonce, caller IV, and counter value `1`, temporarily replace `req->iv` with this synthesized block, and restore the original pointer in `ccp_aes_rfc3686_complete`.

Registration clones one of two default `skcipher_alg` templates and fills in names, block sizes, and IV sizes for each supported mode. Availability is gated by `ccp_version()`.

## Dependencies
- Linux AES, CTR, and skcipher APIs.
- Shared queueing/context helpers from `ccp-crypto.h`.

## Integration Points
- Called by `ccp-crypto-main.c` during algorithm registration.
- Uses the common async queue ordering layer implemented in `ccp-crypto-main.c`.
- Submits generic CCP commands that are later executed by version-specific device back ends.

## Risks
- IV handling is stateful; incorrect completion behavior would break mode chaining semantics.
- ECB/CBC alignment checks happen in software, so callers receive `-EINVAL` before any hardware submission.
- RFC3686 relies on exact nonce/key layout and temporarily rewrites `req->iv`, which makes callback ordering correctness important.

## Test/Build Signals
- Build signals: registers four skcipher variants with async/fallback flags.
- Runtime signals: early `-EINVAL` for invalid key sizes or block lengths, and correct IV mutation on completion.
- Validation should cover all four modes, especially RFC3686 nonce extraction and IV restoration.

# Research: sources/linux/drivers/crypto/ccp/ccp-crypto.h

## Purpose
This header defines the shared data model for CCP crypto API adapters. It contains algorithm wrapper structs, per-transform contexts for AES/DES3/SHA/RSA, request contexts, constants, and prototypes that the algorithm implementation files share.

## Important APIs/Data Structures
- Algorithm wrappers: `struct ccp_crypto_skcipher_alg`, `struct ccp_crypto_aead`, `struct ccp_crypto_ahash_alg`, `struct ccp_crypto_akcipher_alg`.
- Contexts: `struct ccp_aes_ctx`, `struct ccp_des3_ctx`, `struct ccp_sha_ctx`, `struct ccp_rsa_ctx`, and umbrella `struct ccp_ctx`.
- Request contexts: `struct ccp_aes_req_ctx`, `struct ccp_aes_cmac_req_ctx`, `struct ccp_des3_req_ctx`, `struct ccp_sha_req_ctx`, `struct ccp_rsa_req_ctx`.
- Export/import state structs: `struct ccp_aes_cmac_exp_ctx`, `struct ccp_sha_exp_ctx`.
- Helper accessors: `ccp_crypto_skcipher_alg`, `ccp_crypto_ahash_alg`.
- Shared function prototypes for request enqueueing, SG-table assembly, and per-family registration.

## Control Flow
The header itself has no runtime flow, but it shapes all CCP crypto execution paths. Transform init functions populate `struct ccp_ctx`; request methods fill the request-context structs declared here; completion hooks read the same fields; and registration code uses the wrapper structs to hang algorithms off global lists.

## Dependencies
- Linux list/wait/ccp/crypto headers for skcipher, aead, ahash, RSA, AES, CTR, and SHA types.
- Base CCP command definitions from `<linux/ccp.h>`.

## Integration Points
- Consumed by every file in the CCP crypto front-end (`ccp-crypto-*.c`).
- Bridges Linux crypto API types to the generic `struct ccp_cmd` format expected by the base CCP driver.
- Declares the exported registration functions called from `ccp-crypto-main.c`.

## Risks
- Many request structs embed other crypto request structs or assume DMA padding conventions, so layout changes have wide blast radius.
- `struct ccp_ctx` carries completion-function pointers and multiple unioned subcontexts; misuse can cross wires between algorithm families.
- Fallback transform storage in `struct ccp_aes_ctx` makes lifetime management important for XTS and other fallback-enabled modes.

## Test/Build Signals
- Build signals: this header is central to the crypto module; most compile-time type mismatches surface here first.
- Validation comes indirectly through all algorithm families compiling, initializing request sizes correctly, and surviving async completion callbacks.

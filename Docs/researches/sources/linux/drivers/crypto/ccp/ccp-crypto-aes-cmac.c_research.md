# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-aes-cmac.c

## Purpose
This file implements AES-CMAC hashing on top of CCP AES hardware. It handles incremental hashing state, subkey generation (K1/K2), final-block padding rules, export/import of async hash state, and registration of the `cmac(aes)` algorithm.

## Important APIs/Data Structures
- Completion path: `ccp_aes_cmac_complete`.
- Update engine: `ccp_do_cmac_update`, `ccp_aes_cmac_update`, `ccp_aes_cmac_final`, `ccp_aes_cmac_finup`, `ccp_aes_cmac_digest`.
- State management: `ccp_aes_cmac_init`, `ccp_aes_cmac_export`, `ccp_aes_cmac_import`.
- Key setup: `ccp_aes_cmac_setkey`.
- Registration: `ccp_aes_cmac_cra_init` and `ccp_register_aes_cmac_algs`.
- Request/context structs come from `struct ccp_aes_cmac_req_ctx`, `struct ccp_aes_cmac_exp_ctx`, and `struct ccp_ctx`.

## Control Flow
`ccp_aes_cmac_setkey` validates AES key length, derives an AES encryption key schedule in software, encrypts the zero block to obtain `L`, then computes K1 and K2 by left-shift-plus-Rb reduction. It stores those subkeys in scatterlists for later hardware use and finally records the original user key as the actual AES key for the engine.

`ccp_do_cmac_update` is the main state machine. It buffers short partial input, decides how much data can be sent to hardware, keeps one trailing block in reserve when necessary, optionally appends ISO/IEC 9797-1 style `0x80` padding on the final update, builds a combined scatterlist from buffered data, request data, and optional padding, selects K1 or K2 for the final block, and submits an AES encrypt command through `ccp_crypto_enqueue_request`.

On completion, `ccp_aes_cmac_complete` stores any remainder back into the request buffer and copies the final IV into `req->result` when finalizing.

## Dependencies
- Linux async hash API, AES helpers, scatterwalk utilities, and generic crypto support.
- CCP crypto queueing and context layout from `ccp-crypto.h`.

## Integration Points
- Registers `cmac(aes)` through the shared algorithm list used by `ccp-crypto-main.c`.
- Reuses the generic CCP AES engine by encoding CMAC-specific metadata in `struct ccp_cmd`.
- Shares SG-table assembly helper `ccp_crypto_sg_table_add` with other hash implementations.

## Risks
- CMAC correctness depends on the software-derived K1/K2 values exactly matching the standard; bugs here would silently produce wrong tags.
- The logic keeps one block back on non-final aligned updates because the CCP cannot perform a zero-length final operation; that edge-case behavior is easy to regress.
- It allocates SG tables per update and can fail under memory pressure.

## Test/Build Signals
- Build signals: registers a single `ahash_alg` named `cmac(aes)` with async/fallback flags.
- Runtime signals: `req->result` is only updated on finalization; export/import state supports suspend/resume style hashing.
- Validation should cover null-message CMAC, aligned multi-update sequences, unaligned final blocks requiring K2/padding, and state export/import continuity.

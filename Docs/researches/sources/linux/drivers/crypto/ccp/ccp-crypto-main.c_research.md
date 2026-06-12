# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-main.c

## Purpose
This file is the CCP crypto front-end coordinator. It registers all CCP-backed crypto algorithms, provides the async request ordering and backlog layer shared by those algorithms, and exposes helper utilities used across the crypto implementation files.

## Important APIs/Data Structures
- Global algorithm lists: `hash_algs`, `skcipher_algs`, `aead_algs`, `akcipher_algs`.
- Queueing structures: `struct ccp_crypto_queue req_queue` and `struct ccp_crypto_cmd`.
- Core helpers: `ccp_crypto_enqueue_request`, `ccp_crypto_complete`, `ccp_crypto_cmd_complete`, `ccp_crypto_enqueue_cmd`, `ccp_crypto_sg_table_add`.
- Registration lifecycle: `ccp_register_algs`, `ccp_unregister_algs`, `ccp_crypto_init`, `ccp_crypto_exit`.
- Module parameters: `aes_disable`, `sha_disable`, `des3_disable`, `rsa_disable`.

## Control Flow
Module init first checks `ccp_present()` to ensure at least one device exists, initializes the global request queue, and registers enabled algorithm families.

Each crypto algorithm builds a `struct ccp_cmd` and calls `ccp_crypto_enqueue_request`. This wrapper allocates a `struct ccp_crypto_cmd`, saves both `req` and `tfm`, installs `ccp_crypto_complete` as the hardware callback, propagates backlog capability, and hands the command to `ccp_crypto_enqueue_cmd`.

The queueing layer enforces in-order completion per transform: if a command with the same `tfm` is already active or queued, later commands are held in `req_queue.cmds` until the earlier one completes. `ccp_crypto_complete` updates queue state, notifies backlog advancement with `-EINPROGRESS` when needed, invokes the transform-specific completion hook stored in `struct ccp_ctx`, completes the crypto request, and then submits the next held command for that transform.

## Dependencies
- Linux crypto internal APIs for skcipher, ahash, and akcipher registration.
- CCP base-driver exports `ccp_present`, `ccp_version`, and `ccp_enqueue_cmd`.
- Algorithm-specific registration helpers from `ccp-crypto.h`.

## Integration Points
- This is the glue between the Linux crypto API-facing algorithm files and the base `ccp` device driver.
- Every AES/SHA/DES3/RSA/GCM/CMAC/XTS file registers into its family list through this module.
- `ccp_crypto_sg_table_add` is reused by CMAC and SHA for composite scatterlists.

## Risks
- Per-transform ordering is implemented in software with a single global queue and spinlock, so contention can become a bottleneck under many simultaneous transforms.
- Completion logic is subtle: backlog notifications, held-command submission, and transform callbacks all interact, and mistakes could double-complete or reorder requests.
- Partial registration failures rely on `ccp_unregister_algs` to clean up whatever was already registered.

## Test/Build Signals
- Build signals: standalone `module_init`/`module_exit` crypto module and feature-disable module parameters.
- Runtime signals: init refuses to load if no CCP devices are present, and per-family registration errors abort module startup.
- Validation should include multi-request ordering on the same transform, backlog behavior at `CCP_CRYPTO_MAX_QLEN`, and selective family disable via module parameters.

# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-des3.c

## Purpose
This file adds 3DES ECB and CBC skcipher algorithms to the CCP crypto front-end for hardware that supports DES3 operations, namely version 5 devices and later.

## Important APIs/Data Structures
- Completion and request flow: `ccp_des3_complete`, `ccp_des3_crypt`, `ccp_des3_encrypt`, `ccp_des3_decrypt`.
- Key setup: `ccp_des3_setkey`.
- Transform lifecycle: `ccp_des3_init_tfm`.
- Registration metadata: `struct ccp_des3_def`, `des3_algs[]`, `ccp_register_des3_alg`, `ccp_register_des3_algs`.

## Control Flow
`ccp_des3_setkey` validates the supplied 3DES key with `verify_skcipher_des3_key`, records mode and a fixed 168-bit 3DES type, stores the key bytes in the transform context, and initializes a key scatterlist.

`ccp_des3_crypt` checks that a key exists, enforces block alignment for ECB/CBC, captures IV data for CBC, fills a CCP DES3 command with action, mode, key, IV, source, and destination pointers, and enqueues it through the common CCP crypto queue. `ccp_des3_complete` restores the IV after successful non-ECB operations.

Registration copies a default algorithm template into per-mode instances and only registers them when `ccp_version()` reports at least `5.0`.

## Dependencies
- Linux DES/skcipher APIs and validation helpers.
- Shared CCP crypto infrastructure from `ccp-crypto.h`.

## Integration Points
- Registered through `ccp-crypto-main.c` alongside AES, SHA, and RSA algorithms.
- Executed by the version-specific device back end via generic `struct ccp_cmd` submission.

## Risks
- There is no support for version 3 devices, so algorithm availability depends on hardware generation.
- The code assumes full-length 3DES keys and treats other variants by requiring callers to shape keys appropriately.
- Like AES-CBC, IV correctness depends on completion ordering and request context integrity.

## Test/Build Signals
- Build signals: two skcipher algorithms named `ecb(des3_ede)` and `cbc(des3_ede)` registered conditionally.
- Runtime signals: invalid keys or misaligned block sizes fail early with `-EINVAL`.
- Validation should cover both modes, IV propagation in CBC, and absence of registration on pre-v5 hardware.

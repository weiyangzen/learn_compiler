# Research: sources/linux/drivers/crypto/qce/common.h

## Purpose
Collects the shared QCE flag space, algorithm-template structure, size constants, and public helper prototypes used across the Qualcomm Crypto Engine driver family.

## Important APIs/Data Structures
- Flag families for:
  - cipher selection (`QCE_ALG_DES`, `QCE_ALG_3DES`, `QCE_ALG_AES`)
  - hash/auth selection (`QCE_HASH_SHA1`, `QCE_HASH_SHA256`, `QCE_HASH_SHA1_HMAC`, `QCE_HASH_SHA256_HMAC`, `QCE_HASH_AES_CMAC`)
  - mode selection (`QCE_MODE_CBC`, `QCE_MODE_ECB`, `QCE_MODE_CTR`, `QCE_MODE_XTS`, `QCE_MODE_CCM`, `QCE_MODE_CCM_RFC4309`)
  - direction (`QCE_ENCRYPT`, `QCE_DECRYPT`)
- Predicate macros such as `IS_AES()`, `IS_CCM()`, `IS_SHA_HMAC()`, `IS_ENCRYPT()`.
- `struct qce_alg_template`: runtime registration object containing crypto algorithm union, flags, owning `qce_device`, standard IV pointer, and optional zero-message hash.
- Public helpers:
  - `qce_cpu_to_be32p_array()`
  - `qce_check_status()`
  - `qce_get_version()`
  - `qce_start()`

## Control Flow
- Algorithm files tag each registered template with `alg_flags` from this header.
- Shared register-programming code in `common.c` branches almost entirely on the `IS_*` macros defined here.
- `struct qce_alg_template` is the glue object recovered by `to_*_tmpl()` helpers in the per-algorithm headers.

## Dependencies
- Includes Linux crypto and type headers plus internal skcipher/AEAD declarations.
- Expects `struct qce_device` from `core.h`.

## Integration Points
- Used by every QCE source file, making it the central semantic contract for flags and registered algorithm metadata.
- Constants such as `QCE_MAX_IV_SIZE`, `QCE_MAX_NONCE`, and `QCE_SECTOR_SIZE` shape both SG layout and register programming.

## Risks
- The flag space is dense and overlapping by category; incorrect combinations can silently program wrong engine modes.
- `struct qce_alg_template` stores all algorithm families in a union, so registration code must populate the matching member consistently.

## Test/Build Signals
- Widespread inclusion means any signature or macro mistake breaks multiple files immediately at build time.
- Runtime algorithm selection correctness depends on the `IS_*` predicates matching hardware programming in `common.c`.

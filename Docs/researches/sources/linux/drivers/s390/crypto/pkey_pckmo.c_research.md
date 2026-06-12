# Research: sources/linux/drivers/s390/crypto/pkey_pckmo.c

## Purpose

This file implements the CPACF PCKMO-backed protected-key handler for the s390 pkey framework. It supports conversion from clear-key tokens to protected keys, validation and extraction of protected-key tokens, and generation of random protected keys for supported AES, XTS, HMAC, and ECC key types. The handler registers only when the required machine support is available.

## Important APIs/Data Structures

The central object is `pckmo_handler`, a `struct pkey_handler` with callbacks for key recognition, supported key-type recognition, key-to-protected-key conversion, protected-key generation, and verification. Token parsing uses `struct keytoken_header`, `struct clearkeytoken`, `struct protkeytoken`, and `struct protaeskeytoken`.

`pckmo_clr2protkey()` is the core primitive. It maps pkey key types to CPACF PCKMO function codes, queries `CPACF_PCKMO`, checks the required subfunction, prepares the PCKMO parameter block, invokes `cpacf_pckmo()`, and returns the generated protected-key bytes plus the wrapping-key verification pattern.

## Control Flow

`is_pckmo_key()` accepts non-CCA clear-key tokens with a known pkey key type and non-CCA protected-key tokens. `pckmo_key2protkey()` first rejects non-CCA mismatches, then either validates and copies an existing protected-key token or converts a clear-key token through `pckmo_clr2protkey()`. Clear-key conversion is rejected when the caller sets `PKEY_XFLAG_NOCLEARKEY`.

`pckmo_gen_protkey()` generates random clear material, converts it to a protected key to get a valid wrapping-key verification pattern, then replaces the protected key material with random bytes while retaining the wrapping metadata. `pckmo_verify_protkey()` creates a dummy AES-128 protected key and compares its wrapping-key verification pattern against the token under test.

## Dependencies

The implementation depends on CPACF support from `asm/cpacf.h`, CPU feature matching for `S390_CPU_FEATURE_MSA`, AES wrapping-key verification pattern sizing from `<crypto/aes.h>`, randomness from `get_random_bytes()`, and shared pkey token helpers from `pkey_base.h` and `zcrypt_ccamisc.h`.

## Integration Points

The file integrates with the pkey core via `pkey_handler_register()` and `pkey_handler_unregister()`. `pkey_sysfs.c` can call this handler indirectly to generate protected-key sysfs binary attributes. It does not use APQN selection because PCKMO is a CPU instruction path rather than an AP adapter path.

## Risks

Protected-key verification is strongest for AES token forms; non-AES protected key token validation mostly checks sizing and token structure. The static CPACF mask in `pckmo_clr2protkey()` caches the available subfunctions, so incorrect early detection would affect later calls. Buffer-size checks are critical because output includes both key material and `AES_WK_VP_SIZE`. Clear-key paths must preserve the `PKEY_XFLAG_NOCLEARKEY` policy.

## Test/Build Signals

Build requires CPACF and pkey definitions. Module init should fail with `-ENODEV` if PCKMO is unavailable and otherwise register the handler. Runtime tests should cover AES-128/192/256, AES-XTS-128/256, HMAC-512/1024, supported ECC key types, undersized protected-key buffers, invalid token versions, invalid token lengths, disabled PCKMO subfunctions, and clear-key token rejection when `NOCLEARKEY` is set.

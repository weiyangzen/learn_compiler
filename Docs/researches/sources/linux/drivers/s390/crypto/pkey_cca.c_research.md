# Research: sources/linux/drivers/s390/crypto/pkey_cca.c

## Purpose
`pkey_cca.c` implements the CCA protected-key handler. It recognizes CCA key blobs, finds compatible APQNs, converts CCA data/cipher/ECC keys to protected keys, generates secure keys, wraps clear AES keys into CCA keys, verifies CCA keys, and registers these operations with the pkey base.

## Important APIs/Data Structures
The central object is `cca_handler`, a `struct pkey_handler` with callbacks for key recognition, keytype recognition, key-to-protected-key conversion, slowpath conversion, key generation, clear-to-key conversion, verification, and APQN discovery. Helpers include `is_cca_key()`, `cca_apqns4key()`, `cca_apqns4type()`, `cca_key2protkey()`, `cca_gen_key()`, `cca_clr2key()`, `cca_verifykey()`, and `cca_slowpath_key2protkey()`.

## Control Flow
The handler first validates token headers and CCA token-specific structure. APQN discovery uses MKVP matching and minimum hardware types through `cca_findcard2()`. Conversion and generation paths wait for zcrypt API operational readiness, resolve default APQNs when needed, then try candidate APQNs until a zcrypt CCA helper succeeds. Slowpath clear-key conversion builds a temporary CCA data secure key and then derives a protected key.

## Dependencies
The file depends on pkey base definitions and zcrypt CCA helper APIs such as token checks, find-card logic, secure/cipher/ECC conversion, and secure-key generation.

## Integration Points
`pkey_base.c` dispatches CCA requests to this handler after `pkey_cca_init()` registers it. Modular builds provide AP device IDs for CEX4 through CEX8 cards.

## Risks
CCA token parsing must reject short or unsupported blobs. Clear-key use is rejected when `PKEY_XFLAG_NOCLEARKEY` is set. APQN fallback loops convert `0xFFFF/0xFFFF` into discovered candidates, so AP mask and zcrypt readiness affect success.

## Test/Build Signals
Signals include successful handler registration, AP module alias generation for supported CEX cards, valid APQN lookup for current/alternate MKVPs, successful CCA data/cipher protected-key conversion, and expected `-EINVAL`, `-ENODEV`, or `-ENOSPC` on unsupported or undersized requests.

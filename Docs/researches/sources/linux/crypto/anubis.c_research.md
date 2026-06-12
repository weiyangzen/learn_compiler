# Research: sources/linux/crypto/anubis.c

## Purpose
Implements the generic Linux Crypto API backend for the Anubis block cipher. The file contains the full key schedule, encryption/decryption round logic, and module registration for the `anubis` cipher algorithm.

## Important APIs/data structures
- `struct anubis_ctx`: stores key length, round count, and expanded encrypt/decrypt round keys in `E` and `D`.
- `anubis_setkey()`: validates key length and derives both forward and inverse round keys.
- `anubis_crypt()`: shared round function used by both encryption and decryption with a caller-supplied round-key table.
- `anubis_encrypt()` / `anubis_decrypt()`: Crypto API entry points.
- `static struct crypto_alg anubis_alg`: registers the cipher as `anubis` / `anubis-generic`.

## Control flow
- Module init registers `anubis_alg` with `crypto_register_alg()`.
- `cia_setkey` routes to `anubis_setkey()`, which computes the round count from the key size and fills `ctx->E` and `ctx->D`.
- `cia_encrypt` and `cia_decrypt` both call `anubis_crypt()`, differing only in whether they pass the encrypt or decrypt round-key schedule.
- `anubis_crypt()` maps 16-byte input into four 32-bit words, runs `R - 1` full table-driven rounds, applies the last round mask handling, and writes big-endian output words.
- Module exit unregisters the algorithm.

## Dependencies
- Crypto core registration from `<crypto/algapi.h>`.
- Unaligned big-endian helpers from `<linux/unaligned.h>`.
- Module lifecycle from `<linux/module.h>` and `<linux/init.h>`.
- The implementation is self-contained beyond the generic cipher registration layer.

## Integration points
- Consumed through the legacy cipher interface via the Linux Crypto API.
- Advertised with `MODULE_ALIAS_CRYPTO("anubis")`, allowing algorithm lookup or module autoload by cipher name.
- Works with callers that allocate `CRYPTO_ALG_TYPE_CIPHER` transforms.

## Risks
- The implementation uses large static T-tables; correctness depends entirely on table integrity and key schedule math.
- It uses the legacy cipher API rather than newer `skcipher` interfaces, so integration is limited to older cipher frontends.
- There are no local self-tests in this file; regressions would rely on wider crypto test coverage.

## Test/build signals
- Build signal: the file is a standalone loadable cipher module with `module_init(anubis_mod_init)` and `module_exit(anubis_mod_fini)`.
- Registration signal: successful init depends on `crypto_register_alg(&anubis_alg)`.
- No file-local Kconfig or selftest hooks are present in the listed subset.

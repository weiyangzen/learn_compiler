# Research: sources/linux/net/mptcp/crypto.c

## Purpose

`crypto.c` implements the SHA-256 primitives MPTCP uses to derive connection tokens, initial data sequence numbers, and MP_JOIN/ADD_ADDR HMACs.

## Important APIs/Data Structures

- `mptcp_crypto_key_sha()` hashes a 64-bit key and optionally returns the 32-bit token and 64-bit IDSN.
- `mptcp_crypto_hmac_sha()` computes HMAC-SHA256 over caller-provided message bytes using two 64-bit keys as the raw 128-bit key.
- `SHA256_DIGEST_WORDS` sizes the temporary digest array.
- `EXPORT_SYMBOL_GPL(mptcp_crypto_hmac_sha)` is enabled when MPTCP KUnit tests are built as a module.

## Control Flow

`mptcp_crypto_key_sha()` converts the key to big endian, hashes those eight bytes with `sha256()`, takes digest word zero as the host-order token, and takes digest words six and seven as the host-order IDSN. `mptcp_crypto_hmac_sha()` converts both keys to big endian, concatenates them in a two-element array, and calls `hmac_sha256_usingrawkey()`.

## Dependencies

The file depends on `crypto/sha2.h`, endian conversion helpers, and MPTCP declarations from `protocol.h`. It is selected by Kconfig through `CRYPTO_LIB_SHA256` and `CRYPTO_LIB_UTILS`.

## Integration Points

Token creation and lookup use `mptcp_crypto_key_sha()`. MP_JOIN authentication, ADD_ADDR HMAC generation, and the KUnit crypto test use `mptcp_crypto_hmac_sha()`. `options.c` indirectly relies on the HMAC helper when validating and emitting ADD_ADDR options.

## Risks

Endianness is protocol-visible; changing conversions would break interoperability. The token is only 32 bits, so collision handling belongs to token management. The IDSN extraction uses the last 64 bits of the SHA-256 digest via typed pointer access, so alignment and endian assumptions must remain valid on supported architectures.

## Test/Build Signals

Build requires SHA-256 crypto helpers. Runtime and test signals include stable token/IDSN derivation for known keys, successful MP_JOIN authentication, valid ADD_ADDR HMACs, and passing `mptcp-crypto` KUnit vectors.

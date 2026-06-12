# Research: sources/linux/crypto/ecdh_helper.c

## Purpose
`ecdh_helper.c` defines the packed secret format for ECDH KPP configuration.

## Important APIs and Data Structures
The exported APIs are `crypto_ecdh_key_len()`, `crypto_ecdh_encode_key()`, and `crypto_ecdh_decode_key()`.

The packed layout is `struct kpp_secret` followed by a `short`-sized `key_size` field and the raw private-key bytes referenced by `struct ecdh`.

## Control Flow
`crypto_ecdh_key_len()` computes the exact encoded size.

`crypto_ecdh_encode_key()` validates the buffer length against that exact size, writes the KPP secret header with type `CRYPTO_KPP_SECRET_TYPE_ECDH`, writes `key_size`, and appends the raw key bytes.

`crypto_ecdh_decode_key()` parses the same layout, verifies the secret type and total encoded length, then points `params->key` directly into the caller’s buffer without allocating memory.

## Dependencies
The file depends on the generic KPP secret header and the `struct ecdh` definition from `crypto/ecdh.h`.

## Integration Points
`ecdh.c` uses these helpers to import user-supplied ECDH private keys through the standard KPP secret interface.

Any in-kernel component that wants to configure an ECDH KPP tfm via `set_secret` must produce this format.

## Risks
As with the DH helper, decoded pointers alias the original buffer. Callers must keep that memory alive while reading the decoded parameters.

The encoded format is intentionally minimal and does not carry curve ID information. Curve selection happens through the chosen algorithm name, not the packed secret.

## Test/Build Signals
The three GPL exports are the main build signal.

Useful runtime checks are round-trip encode/decode and rejection of wrong type tags, truncated buffers, or mismatched declared length.

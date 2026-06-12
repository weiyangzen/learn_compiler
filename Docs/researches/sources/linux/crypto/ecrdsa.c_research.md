# Research: sources/linux/crypto/ecrdsa.c

## Purpose
`ecrdsa.c` implements EC-RDSA verification for GOST-style elliptic-curve signatures and parses ASN.1-encoded public keys plus their associated curve/digest parameters.

## Important APIs and Data Structures
`struct ecrdsa_ctx` stores the algorithm OID, curve OID, digest OID/name/length, raw public-key bytes, resolved `struct ecc_curve *`, and a cached `ecc_point`.

Verification is implemented by `ecrdsa_verify()`. ASN.1 decode callbacks include `ecrdsa_param_curve()`, `ecrdsa_param_digest()`, and `ecrdsa_parse_pub_key()`. Public-key import is driven by `ecrdsa_set_pub_key()`.

The file uses curve definitions from `ecrdsa_defs.h` and BER decoders generated from `ecrdsa_params.asn1.h` and `ecrdsa_pub_key.asn1.h`.

## Control Flow
`ecrdsa_set_pub_key()` first decodes `SubjectPublicKeyInfo`-style BER input, then reads trailing parameter metadata appended after the key buffer, determines whether the key is 256-bit or 512-bit GOST, sets the expected Streebog digest name/OID/length, decodes the algorithm parameters to resolve the curve, validates that curve size and digest size match, imports the little-endian public-key coordinates, and performs partial public-key validation.

`ecrdsa_verify()` enforces the core EC-RDSA size relationships: digest length, curve size, and half-signature size must all match. It loads `s` and `r` from big-endian signature encoding, converts the digest from little-endian form, reduces it modulo `q`, computes `v = e^-1 mod q`, derives `z1` and `z2`, computes `C = z1*P + z2*Q` with Shamir multiplication, reduces `C.x` modulo `q`, and accepts only if that value equals `r`.

Module init registers a single `sig_alg` named `ecrdsa`.

## Dependencies
The file depends on ECC math exports, OID lookup support, Streebog digest naming conventions, and generated ASN.1 decoders.

The mapping from OIDs to curves is embedded locally in `get_curve_by_oid()`.

## Integration Points
This module bridges X.509-ish/GOST public-key packaging with the kernel `crypto_sig` API. Key management or certificate parsing code can feed BER-encoded public keys directly to `set_pub_key()`.

It reuses the same generic ECC arithmetic core as ECDSA, but with GOST curve tables and different endian/signature conventions.

## Risks
The public-key parser is tightly coupled to the exact key packaging produced by the generated ASN.1 decoder and the extra algorithm/parameter trailer parsing. That coupling is easy to break if the surrounding key format changes.

Endian handling is nontrivial: signatures are parsed big-endian while digests and public keys are imported little-endian. Any change here is high risk.

Only a subset of possible GOST OIDs is implemented. Unsupported curves return `NULL` or `-ENOPKG`, so compatibility depends on the key material matching the built-in table.

## Test/Build Signals
Runtime signals are successful registration of `ecrdsa` / `ecrdsa-generic` and successful BER public-key parsing for supported OIDs.

Useful functional checks are verification against known 256-bit and 512-bit EC-RDSA vectors and rejection of unsupported curve/digest combinations.

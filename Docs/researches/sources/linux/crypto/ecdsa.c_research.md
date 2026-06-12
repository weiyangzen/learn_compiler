# Research: sources/linux/crypto/ecdsa.c

## Purpose
`ecdsa.c` implements generic ECDSA verification for multiple NIST curves and registers the companion signature-encoding templates from `ecdsa-x962.c` and `ecdsa-p1363.c`.

## Important APIs and Data Structures
`struct ecc_ctx` holds the selected curve, cached public key coordinates, and an `ecc_point` view over those coordinates.

The core math lives in `_ecdsa_verify()`, while the crypto-sig API entry points are `ecdsa_verify()`, `ecdsa_set_pub_key()`, `ecdsa_key_size()`, `ecdsa_digest_size()`, and the curve-specific init functions.

The file registers four `struct sig_alg` instances: `ecdsa-nist-p192`, `ecdsa-nist-p256`, `ecdsa-nist-p384`, and `ecdsa-nist-p521`.

## Control Flow
Curve init functions select the desired `ecc_curve` through `ecdsa_ecc_ctx_init()`. `ecdsa_set_pub_key()` resets the context, requires RFC 5480 uncompressed point encoding (`0x04 || X || Y`), imports coordinates, and validates the public key with `ecc_is_pubkey_valid_full()`.

`ecdsa_verify()` checks that a public key is set, validates the raw signature size, truncates the digest to the curve’s limb width if necessary, converts the digest bytes into limb form, and calls `_ecdsa_verify()`.

`_ecdsa_verify()` performs textbook ECDSA verification: reject out-of-range `r`/`s`, compute `s^-1 mod n`, derive `u1` and `u2`, calculate `u1*G + u2*Q` using `ecc_point_mult_shamir()`, reduce the resulting x-coordinate modulo `n` when necessary, and compare it against `r`.

Module init registers the curve-specific algorithms, skips P-192 if policy disallows it, and then registers the `x962` and `p1363` templates. Exit unregisters templates and algorithms in reverse order.

## Dependencies
The file depends on the ECC core math, the template objects defined in `ecdsa-x962.c` and `ecdsa-p1363.c`, and the generic `crypto_sig` registration infrastructure.

## Integration Points
This file is the central ECDSA provider in the subset. Other code can use the raw verifier algorithms directly or instantiate `x962(...)` / `p1363(...)` wrappers on top of them.

The sig API here is verify-only. Public-key loading uses the same uncompressed point format used in X.509 SubjectPublicKeyInfo payloads once ASN.1 wrapping has been removed by higher layers.

## Risks
Digest truncation is deliberate: the code accepts digests larger than the curve order width and only consumes the leftmost bytes that fit into the curve limb buffer. Callers must understand that this matches ECDSA conventions rather than requiring digest size to equal key size.

The file supports only uncompressed public keys and only verification, not signing.

P-192 registration is conditional, so availability differs by system policy and FIPS mode.

## Test/Build Signals
Runtime signals include successful registration of the four curve-specific algorithms plus the `x962` and `p1363` templates.

Useful functional checks are: public-key rejection for compressed/invalid points, verification success on known ECDSA vectors across P-256/P-384/P-521, and correct wrapper behavior when instantiated through the encoding templates.

# Research: sources/linux/crypto/ecdh.c

## Purpose
`ecdh.c` implements generic ECDH KPP algorithms for several NIST curves. It lets callers either generate a public key from a private key or compute a shared secret from a peer public key.

## Important APIs and Data Structures
`struct ecdh_ctx` stores the selected curve ID, limb count, and private key limbs.

The core entry points are `ecdh_set_secret()`, `ecdh_compute_value()`, and `ecdh_max_size()`. Three init functions bind concrete curves: `ecdh_nist_p192_init_tfm()`, `ecdh_nist_p256_init_tfm()`, and `ecdh_nist_p384_init_tfm()`.

## Control Flow
`ecdh_set_secret()` decodes the packed secret with `crypto_ecdh_decode_key()`. If the caller supplied no private key bytes, it generates one with `ecc_gen_privkey()`. Otherwise it imports the bytes into `ctx->private_key` and validates them with `ecc_is_key_valid()`.

`ecdh_compute_value()` branches on `req->src`. With no source SG, it generates a public key by calling `ecc_make_pub_key()`. With a source SG, it requires an exact public-key input length of `2 * nbytes`, copies the peer point into a temporary buffer, and calls `crypto_ecdh_shared_secret()`. In both cases it copies the resulting bytes into the destination SG, truncated to `req->dst_len` if needed.

`ecdh_max_size()` returns the serialized public-key size because the largest result this interface produces is an affine point `(x,y)`.

Module init registers P-256 and P-384 unconditionally and P-192 opportunistically, since P-192 may be disallowed in FIPS mode.

## Dependencies
The file depends on the ECC core exported by `ecc.c`, the packed-secret helpers in `ecdh_helper.c`, scatterlist buffer-copy helpers, and the KPP framework.

## Integration Points
Algorithms are registered as `ecdh-nist-p192`, `ecdh-nist-p256`, and `ecdh-nist-p384`, all using the generic ECC backend.

The file is the main glue between the generic KPP API and the lower-level ECC math code. It chooses the curve-specific sizes and translates SG-backed requests into flat buffers acceptable to the ECC helpers.

## Risks
Input lengths are strict. Shared-secret computation requires an exact serialized `(x,y)` public key length; shorter or longer inputs are rejected.

The function allocates temporary public/shared-secret buffers on each request. Failures are cleanly handled, but the hot path is allocation-dependent.

P-192 registration is conditional in practice, so callers cannot assume it exists on all builds or in all runtime modes.

## Test/Build Signals
The build/runtime signals are successful registration of the three KPP algorithms and proper module aliases under `ecdh`.

Good runtime checks include private-key auto-generation when no secret is provided, public-key generation, shared-secret agreement against known vectors, and failure on malformed public-key lengths.

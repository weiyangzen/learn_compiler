# Research: sources/linux/crypto/dh.c

## Purpose
`dh.c` implements generic finite-field Diffie-Hellman as a KPP (key pair primitives) algorithm and also defines RFC 7919 FFDHE safe-prime templates that wrap the generic `dh` implementation with fixed groups and generated private keys.

## Important APIs and Data Structures
`struct dh_ctx` stores the prime `p`, generator `g`, and private exponent `xa` as MPIs.

Core generic-DH entry points are `dh_set_secret()`, `dh_compute_value()`, `dh_max_size()`, and `dh_exit_tfm()`.

Safe-prime support introduces `struct dh_safe_prime`, `struct dh_safe_prime_instance_ctx`, and `struct dh_safe_prime_tfm_ctx`, plus helpers like `dh_safe_prime_gen_privkey()`, `dh_safe_prime_set_secret()`, and `dh_safe_prime_prepare_dh_req()`.

## Control Flow
Generic DH starts with `dh_set_secret()`: existing MPIs are cleared, the packed key is decoded with `crypto_dh_decode_key()`, group parameters are validated, `p`/`g` are loaded as MPIs, and the private key is imported into `xa`.

`dh_compute_value()` handles both public-key generation and shared-secret derivation. If `req->src` is absent, it computes `g^xa mod p`. If `req->src` is present, it interprets it as the peer public key, optionally validates it in FIPS mode, computes `yb^xa mod p`, runs additional FIPS shared-secret checks, and writes the MPI result back to the destination scatterlist.

FIPS-specific logic is important: parameter size minimums rise to 2048 bits, public keys are validated against subgroup membership for safe-prime groups, generated public keys may be rejected with `-EAGAIN`, and bad shared secrets become `-EBADMSG`.

The safe-prime templates avoid caller-supplied `p`/`g`. `dh_safe_prime_set_secret()` decodes only the optional private key, injects the fixed safe-prime group and generator 2, generates a private key when absent using SP800-56A-style oversampling and reduction, repacks the resulting DH secret, and forwards it to a spawned child `dh` tfm. Public-key/shared-secret requests are then proxied to that child through nested `kpp_request`s.

## Dependencies
The file depends on the MPI library, `crypto/dh.h` secret packing helpers, the KPP framework, `crypto_stdrng_get_bytes()` for safe-prime private key generation, and FIPS policy state from `linux/fips.h`.

The FFDHE templates are conditionally built under `CONFIG_CRYPTO_DH_RFC7919_GROUPS`.

## Integration Points
Generic `dh` is registered as a `kpp_alg`, and the fixed-group templates `ffdhe2048`, `ffdhe3072`, `ffdhe4096`, `ffdhe6144`, and `ffdhe8192` are registered as crypto templates that must wrap the generic `dh` implementation.

Callers use packed KPP secrets rather than raw MPIs directly, so this file integrates tightly with `dh_helper.c`.

The safe-prime wrappers are especially relevant for users that want standards-compliant groups without handling huge group constants in their own code.

## Risks
MPI-heavy code is allocation-sensitive and can fail with `-ENOMEM` in multiple paths.

The behavior in FIPS mode differs materially from non-FIPS mode, including parameter-size checks, public-key validation, and rejection of some computed outputs. Code using this algorithm needs to tolerate `-EAGAIN` and `-EBADMSG`.

The safe-prime private-key generator implements a reduction trick over oversampled random bytes. It is efficient, but it is also mathematically dense; modifications would need proof-level care.

## Test/Build Signals
Build/runtime signals include successful registration of `dh` and, when enabled, the five FFDHE templates.

Useful functional signals are successful packed-secret decode/encode, public-key generation without `req->src`, shared-secret derivation with a peer public key, and template instantiation of `ffdhe*` names over the `dh` backend.

# Research: sources/linux/crypto/ecc.c

## Purpose
`ecc.c` is the kernel crypto subsystem’s core elliptic-curve arithmetic implementation. It provides curve lookup, point allocation, big-integer helpers, modular arithmetic, point addition/multiplication, key validation, public-key derivation, and ECDH shared-secret computation.

## Important APIs and Data Structures
Exported APIs include `ecc_get_curve25519()`, `ecc_get_curve()`, `ecc_digits_from_bytes()`, `ecc_alloc_point()`, `ecc_free_point()`, `vli_is_zero()`, `vli_num_bits()`, `vli_from_be64()`, `vli_from_le64()`, `vli_cmp()`, `vli_sub()`, `vli_mod_mult_slow()`, `vli_mod_inv()`, `ecc_point_is_zero()`, `ecc_point_mult_shamir()`, `ecc_is_key_valid()`, `ecc_gen_privkey()`, `ecc_make_pub_key()`, `ecc_is_pubkey_valid_partial()`, `ecc_is_pubkey_valid_full()`, and `crypto_ecdh_shared_secret()`.

The file manipulates `struct ecc_curve` and `struct ecc_point`, using fixed-width `u64` limb arrays sized by `ndigits`.

Internally it defines a large `vli_*` family for limb arithmetic and several modular-reduction strategies, including specialized fast reductions for NIST P-192/P-256/P-384/P-521 and generic slow/Barrett-style reductions for other curves.

## Control Flow
Curve selection is straightforward: `ecc_get_curve()` maps curve IDs to compile-time curve definitions from `ecc_curve_defs.h`.

Higher-level operations layer on top of the limb math. `ecc_gen_privkey()` repeatedly samples random bytes, masks down to the curve bit length, and checks the result with `__ecc_is_key_valid()`. `ecc_make_pub_key()` allocates a point, multiplies the curve generator by the private key, and serializes the coordinates. `crypto_ecdh_shared_secret()` imports a peer public key, validates it, multiplies it by the local private scalar, and exports the x-coordinate-like shared secret material.

Verification helpers use two stages: `ecc_is_pubkey_valid_partial()` checks affine bounds and the curve equation, while `ecc_is_pubkey_valid_full()` additionally verifies subgroup membership by multiplying the point by the curve order.

Point multiplication uses Jacobian/projective formulas and Shamir’s trick (`ecc_point_mult_shamir()`) to accelerate mixed double-scalar operations used by signature verification.

## Dependencies
The file depends on compile-time curve tables from `ecc_curve_defs.h`, kernel RNG services, FIPS policy state, and generic crypto helpers for ECDH-facing interfaces.

## Integration Points
This is foundational infrastructure for `ecdh.c`, `ecdsa.c`, `ecrdsa.c`, and any other crypto code that needs kernel-side ECC math.

Because many helpers are exported, the file also defines part of the kernel-internal ABI for ECC-related modules.

The presence of `ecc_get_curve25519()` is notable: curve25519 parameters are exposed here, even though the higher-level NIST ECDH/ECDSA code in this subset uses the classic Weierstrass curves.

## Risks
The file is mathematically dense and highly optimized. Small changes to limb ordering, reduction formulas, or Jacobian conversions can introduce subtle correctness bugs.

Different curves use different reduction strategies. NIST curves use custom fast paths, while some GOST curves rely on more generic paths, so testing has to cover multiple families.

Many exported routines operate on caller-provided limb arrays and point buffers; misuse of `ndigits` or byte-order conversion at call sites is a common integration hazard.

## Test/Build Signals
The primary signals are the large set of exported symbols and successful use by ECDH/ECDSA/ECRDSA modules.

Meaningful runtime checks are key generation validity, public-key validation on each supported curve family, and successful shared-secret or signature-verification flows that exercise both generic and fast reduction code paths.

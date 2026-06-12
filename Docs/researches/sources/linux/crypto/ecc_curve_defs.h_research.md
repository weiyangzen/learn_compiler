# Research: sources/linux/crypto/ecc_curve_defs.h

## Purpose
`ecc_curve_defs.h` is a compile-time data header that defines the curve parameters consumed by `ecc.c`. It contains the field primes, subgroup orders, curve coefficients, generator points, and bit widths for the NIST P-192/P-256/P-384/P-521 curves plus curve25519 parameter data.

## Important APIs and Data Structures
The key data structures are the static `struct ecc_curve` objects `nist_p192`, `nist_p256`, `nist_p384`, `nist_p521`, and `ecc_25519`, along with the backing `u64` arrays for each curve’s `p`, `n`, `a`, `b`, and generator coordinates.

For the NIST curves, each `struct ecc_curve` includes both generator x/y coordinates and subgroup order data. The curve25519 definition is leaner and only includes the x-coordinate generator, prime, and `a` parameter because it is used differently by consumers.

## Control Flow
There is no executable control flow in this header. Its role is to provide static objects that `ecc.c` returns from `ecc_get_curve()` and `ecc_get_curve25519()`.

## Dependencies
The header depends on `struct ecc_curve` and related definitions from `crypto/internal/ecc.h`, which are visible through the including `.c` file.

## Integration Points
`ecc.c` includes this header directly and uses the objects as the authoritative source of curve parameters.

The exact limb ordering in these arrays defines the contract for all math in `ecc.c`, `ecdh.c`, and signature verification code built on top of it.

## Risks
Although it is “just data,” the risk surface is high: a single incorrect limb in `p`, `n`, `a`, `b`, or the generator coordinates would invalidate all higher-level ECC operations for that curve.

The header uses `static` definitions, so it is meant to be included in a single implementation unit. Reusing it elsewhere without care would duplicate large objects.

The include guard name is misspelled as `_CRYTO_ECC_CURVE_DEFS_H`, which is harmless if unique, but worth noting for consistency and grepability.

## Test/Build Signals
Build signal is simple inclusion by `ecc.c` with no unresolved symbols.

Runtime validation comes indirectly through successful ECC key generation, public-key validation, ECDH shared-secret derivation, and ECDSA verification on each curve family defined here.

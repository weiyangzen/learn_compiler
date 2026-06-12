# Research: sources/linux/crypto/ecrdsa_defs.h

## Purpose
`ecrdsa_defs.h` is the compile-time parameter table for the GOST curves used by `ecrdsa.c`.

## Important APIs and Data Structures
The header defines `ECRDSA_MAX_SIG_SIZE` and `ECRDSA_MAX_DIGITS`, then declares static `struct ecc_curve` objects for:

- `gost_cp256a`
- `gost_cp256b`
- `gost_cp256c`
- `gost_tc512a`
- `gost_tc512b`

Each curve has backing `u64` arrays for generator coordinates, prime `p`, order `n`, and coefficients `a`/`b`.

## Control Flow
There is no executable logic here. `ecrdsa.c` includes the header and returns pointers to these static objects from `get_curve_by_oid()`.

## Dependencies
The header depends on `struct ecc_curve` from `crypto/internal/ecc.h`.

## Integration Points
This file is the authoritative mapping target for supported GOST signature curves inside the EC-RDSA verifier.

One noteworthy integration detail is that `cp256c_p[]` includes extra precomputed values for Barrett reduction, so it is designed to work with the generic ECC math implementation’s reduction strategy rather than being just a literal field prime.

## Risks
As with the NIST curve header, these are high-impact constants: any incorrect limb would invalidate key parsing or signature verification for the affected curve.

The definitions are `static` and intended for inclusion by a single implementation file. Reuse elsewhere would duplicate large curve objects.

The include guard has the same `CRYTO` misspelling pattern as the NIST header, which is benign but inconsistent.

## Test/Build Signals
The main signal is successful inclusion by `ecrdsa.c` and successful verification on supported GOST key/signature vectors.

Coverage should include all five curve objects, especially `cp256c`, whose field representation is less straightforward than the others.

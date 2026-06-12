# Research: sources/linux/scripts/crypto/gen-fips-testvecs.py

## Purpose
This generator emits C definitions for FIPS power-on self-test vectors used by `lib/crypto/fips.h`. It creates deterministic test data, key material, HMAC digests, SHA3-256 digest, and AES-CMAC value.

## Important APIs/Data Structures
Constants are `fips_test_data` and `fips_test_key`. `print_static_u8_array_definition(name, value)` prints `static const u8` arrays with `__initconst __maybe_unused`. The script uses Python HMAC/hash APIs and `cryptography` AES-CMAC.

## Control Flow
Execution is top-level: print SPDX and include lines, print data/key arrays, loop over `sha1`, `sha256`, and `sha512` HMACs, print SHA3-256, construct AES with the fixed key, compute CMAC over fixed data, and print the result.

## Dependencies
It requires Python `hashlib`, `hmac`, and the third-party `cryptography` package, specifically `cryptography.hazmat.primitives.ciphers` and `cryptography.hazmat.primitives.cmac`.

## Integration Points
The generated output is intended to become or update `lib/crypto/fips.h`. Kernel C code includes `<linux/fips.h>` and consumes the generated arrays for self-test comparisons.

## Risks
The script has no CLI and always emits to stdout, so build rules must redirect output correctly. It relies on `cryptography` accepting a 16-byte AES key. Any change to fixed data/key bytes changes all generated vectors and must be coordinated with kernel tests.

## Test/Build Signals
Signals are reproducible stdout across runs, successful import of `cryptography`, and generated C that compiles where `u8`, `__initconst`, and `__maybe_unused` are defined. Verification should compare known digests and run the consuming FIPS crypto self-tests.

# Research: sources/linux/crypto/krb5/selftest_data.c

## Purpose
Provides the static RFC-derived test vectors consumed by the Kerberos selftest driver. It is pure data: each exported array describes expected inputs and outputs for PRF computation, key derivation, encryption, and MIC generation across supported enctypes.

## Important APIs/data structures
The file populates arrays of `struct krb5_prf_test`, `struct krb5_key_test`, `struct krb5_enc_test`, and `struct krb5_mic_test` defined by the local Kerberos internal header. Each entry carries an enctype id plus hex or quoted string fields such as base keys, usage numbers, plaintext, ciphertext, or expected authenticators. Sentinel terminators mark the end of each array.

## Control flow
There is no executable control flow in this translation unit. The consumer in `selftest.c` linearly walks each array until it hits the sentinel, decoding strings and dispatching checks based on the associated enctype and vector type.

## Dependencies
Depends only on the local `internal.h` definitions for enctype constants and test structure layouts. The vector contents are aligned with external Kerberos specifications such as RFC 8009 and related Kerberos crypto profile documents, but that specification knowledge is encoded as constants rather than executable logic here.

## Integration points
This file is tightly bound to `sources/linux/crypto/krb5/selftest.c`, which imports the arrays directly and treats them as the authoritative correctness corpus for the Kerberos crypto profile implementation. Any update to enctype support, expected digest lengths, or RFC behavior should be reflected here so the selftest keeps pace with the implementation.

## Risks
The main risk is drift between the vector contents and the implementation or RFC revisions. Because the file is declarative, subtle mistakes such as wrong usage numbers, truncated hex strings, or stale expected outputs can cause misleading selftest failures that look like algorithm defects. Coverage risk is also significant: unsupported paths are not represented unless vectors are added.

## Test/build signals
Build success mostly confirms that the structure fields and enctype constants still match the declarations in `internal.h`. Runtime validation comes indirectly through `krb5_selftest()`: every vector in these arrays must decode cleanly and compare equal to computed outputs for the selftest suite to pass.

# Research: sources/linux/crypto/tcrypt.h

## Purpose
`tcrypt.h` provides static benchmark templates and small helper structures used by `tcrypt.c`. It is data-only support for the crypto benchmarking module rather than executable test logic.

## Important APIs And Data Structures
- `struct cipher_speed_template`: pairs a literal key buffer with its key length.
- `struct aead_speed_template`: same idea for AEAD benchmark setup.
- `struct hash_speed`: describes a digest benchmark shape using total buffer length (`blen`) and per-update chunk length (`plen`).
- Template datasets:
- `des3_speed_template[]` for fixed 3DES speed tests.
- `speed_template_*[]` arrays encoding candidate key sizes for ciphers.
- `aead_speed_template_*[]` arrays encoding AEAD key-size variants.
- `generic_hash_speed_template[]` describing buffer/update-size combinations for hash benchmarks.

## Control Flow
This header has no runtime control flow of its own. `tcrypt.c` indexes these arrays to decide which key sizes, block lengths, and per-update chunk sizes to feed into the various benchmark helpers. Sentinel zero values terminate the key-size arrays, and the hash template ends with a `{ .blen = 0, .plen = 0 }` marker.

## Dependencies
- No external functional dependencies beyond standard C types and the inclusion context of `tcrypt.c`.
- The template contents assume the interpretation logic implemented in `tcrypt.c`.

## Integration Points
- `tcrypt.c` includes this header directly and uses its arrays in many `mode` cases, including DES3, SM4, and generic hash benchmark dispatch.
- The chosen template shapes influence both performance coverage and API-path coverage, since different key sizes can select different validation paths in target algorithms.

## Risks
- The header encodes benchmark policy in raw arrays, so changing a sentinel or key length silently alters which tests run.
- There is no metadata alongside the templates explaining why each size set exists; maintainers need to cross-reference `tcrypt.c` mode cases to understand the effect of edits.
- Fixed literal keys are acceptable for benchmarking, but they are not intended as security guidance or validation data beyond this harness.

## Test/Build Signals
- Build signal is simply successful inclusion by `tcrypt.c`.
- Runtime effects are indirect: if a sentinel is wrong or a key length mismatches an algorithm’s accepted sizes, benchmark setup in `tcrypt.c` will fail or skip expected coverage.
- The end-marker entries in `generic_hash_speed_template[]` are critical test-loop termination signals.

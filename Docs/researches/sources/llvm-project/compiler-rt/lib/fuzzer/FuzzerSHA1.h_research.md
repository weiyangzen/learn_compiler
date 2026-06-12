# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerSHA1.h

## Purpose

`FuzzerSHA1.h` declares the SHA1 utility surface used internally by libFuzzer to name corpus units and artifacts.

## Important APIs and Data Structures

- `kSHA1NumBytes` is the 20-byte SHA1 digest size.
- `ComputeSHA1(const uint8_t *Data, size_t Len, uint8_t *Out)` writes a raw digest.
- `Sha1ToString(const uint8_t Sha1[kSHA1NumBytes])` formats a digest as a string.
- `Hash(const Unit &U)` computes and formats a digest for a corpus unit.

## Control Flow

Callers pass raw bytes or a `Unit`, receive either a binary digest or a string, and use the result for stable filenames and reporting. The header only declares the API; the private implementation lives in `FuzzerSHA1.cpp`.

## Dependencies

The header depends on `FuzzerDefs.h`, `<cstddef>`, and `<stdint.h>`.

## Integration Points

It is included by `FuzzerInternal.h` and used in the loop, corpus, merge, artifact, and diagnostics paths that need stable unit identifiers.

## Risks

The digest length and string format are persistent behavioral contracts for corpus storage. Callers must provide at least `kSHA1NumBytes` bytes for `ComputeSHA1()` output.

## Test and Build Signals

Signals include successful compilation of all hash users, deterministic artifact filenames, and matching raw/string SHA1 values in unit tests or reproducibility checks.

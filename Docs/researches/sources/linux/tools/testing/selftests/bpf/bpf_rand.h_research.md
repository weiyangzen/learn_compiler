# Research: sources/linux/tools/testing/selftests/bpf/bpf_rand.h

## Purpose
Provides simple user-space random helpers for BPF selftest support code.

## Important APIs/data structures
Defines `bpf_rand_mask(mask)`, generated `bpf_rand_u8/u16/u24/u32/u40/u48/u56/u64(shift)` helpers, `bpf_semi_rand_init()`, and `bpf_semi_rand_get()`.

## Control flow
Random values are assembled from `rand()` chunks, masked to the requested width, and right-shifted. Semi-random mode seeds `srand(time(NULL))` and returns `rand()`.

## Dependencies
Includes `stdint.h`, `stdlib.h`, and `time.h`.

## Integration points
Used by selftests that need reproducible-enough random inputs without pulling in a larger generator.

## Risks
`rand()` is not cryptographic and may vary by libc. Time-based seeding reduces reproducibility unless callers control seeding.

## Test/build signals
Header-only compile success and plausible nonconstant values in generated tests are the expected signals.

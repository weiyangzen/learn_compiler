# Research: sources/linux/lib/reed_solomon/test_rslib.c

## Purpose
This file is a kernel module selftest for the generic Reed-Solomon library. It generates random codewords, injects errors and erasures, verifies correction up to capacity, and checks that beyond-capacity outcomes do not silently return non-codewords.

## Important APIs/Data Structures
Test parameters include verbosity `v`, erasure-without-symbol-corruption toggle `ewsc`, and beyond-capacity toggle `bc`. `struct etab` enumerates RS code parameters and trial counts. `struct wspace` holds sent words, received words, syndromes, correction buffers, and error-location arrays. Statistics structs `estat` and `bcstat` track decode correctness and beyond-capacity outcomes.

## Control Flow
`run_exercise()` initializes an RS control for each table entry, allocates workspace, then tests several pad lengths. `get_rcw_we()` creates a random systematic codeword with `encode_rs16()`, copies it, injects random symbol errors and erasures, and records positions. `exercise_rs()` runs three interfaces: correction buffer, caller-provided syndrome, and in-place correction. `exercise_rs_bc()` injects errors beyond correction capacity, accepts decoder failure, but verifies any returned success is still a valid codeword. Module init runs all table entries and returns `-EAGAIN` so the module unloads after testing.

## Dependencies
The test depends on `<linux/rslib.h>`, module parameters, kernel random APIs, slab allocation, and the 16-bit RS encode/decode wrappers. It requires the RS library to be built with the needed encoder/decoder support.

## Integration Points
This is the primary local behavioral test for `reed_solomon.c`, `encode_rs.c`, and `decode_rs.c`. It exercises both normal correction and error-detection behavior beyond capacity.

## Risks
The test is randomized, so runtime and exact cases vary. Large trial counts for small fields can be expensive. It focuses on `encode_rs16()`/`decode_rs16()` and does not directly cover 8-bit wrappers. The correction-buffer path assumes returned `derrlocs` line up with `corr` entries.

## Test/Build Signals
Loading the module logs progress depending on `v` and ends with either `rslib: test ok` or `rslib: test failed`. A negative allocation result returns `-ENOMEM`; normal completion returns `-EAGAIN` for immediate unload.


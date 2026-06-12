# Research: sources/linux/lib/tests/memcpy_kunit.c

## Purpose
This file tests kernel `memcpy()`, `memmove()`, `memset()`, and related memset field helpers across small structured buffers, large non-overlapping copies, and overlapping memmove windows.

## Important APIs/Data Structures
- `struct some_bytes` overlays a 32-byte array with typed fields and a padding hole for field-relative memset checks.
- `check()` and `compare()` validate byte-for-byte initialization and copy results.
- `large_src`, `large_dst`, and `large_zero` provide deterministic large-buffer validation surfaces.
- Helper functions `set_random_nonzero()`, `init_large()`, `copy_large_test()`, `next_step()`, and `inner_loop()` drive broad copy/overlap coverage.

## Control Flow
The simple tests verify static initialization, direct struct assignment, full overwrites, partial middle overwrites, argument side-effect behavior, and overlapping memmove. Large tests fill random source data, copy many lengths across destination offsets, verify untouched regions remain zero, and reset the destination between iterations. The overlap test samples sensitive edge windows by stepping densely near copy boundaries and wider in the middle.

## Dependencies
The file depends on KUnit, random bytes, memory comparison/search helpers, scheduler rescheduling, and core string/memory APIs. It includes several allocation headers but primarily uses static arrays.

## Integration Points
The suite registers as `memcpy`. Its slow cases are marked with `KUNIT_CASE_SLOW`, integrating with KUnit filtering for expensive memory-copy coverage. It is a regression surface for architecture-specific optimized memory routines and generic memset helper macros such as `memset_after()` and `memset_startat()`.

## Risks
The large tests can be expensive and call `cond_resched()` to reduce stall risk. Random source data is forced non-zero at edges but still varies per run. The overlap sampler is intentionally not exhaustive, so very narrow architecture-specific overlap bugs outside sampled windows may escape.

## Test/Build Signals
Expected signals are successful `memset`, `memcpy`, `memcpy_large`, `memmove`, `memmove_large`, and `memmove_overlap` KUnit cases. Failures include detailed size and offset messages for large-copy mismatches.

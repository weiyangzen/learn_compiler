# Research: sources/linux/drivers/gpu/drm/i915/gt/st_shmem_utils.c

## Purpose
This file provides a mock selftest for the shmem utility helpers, currently focused on validating basic create/read behavior.

## Important APIs/Data Structures
`igt_shmem_basic()` constructs a small `u32` array, creates a shmem file with `shmem_create_from_data()`, reads it back with `shmem_read()`, and compares the result. `shmem_utils_mock_selftests()` registers the subtest.

## Control Flow
The selftest creates a file from known data, returns immediately on allocation error, zeroes a destination array, reads from file offset zero, compares the copied bytes with `memcmp()`, and releases the file with `fput()`.

## Dependencies
It depends on `i915_selftest.h`, `shmem_utils.h`, shmem file lifetime via `fput()`, and standard memory comparison helpers.

## Integration Points
The file integrates with the i915 mock selftest runner through `i915_subtest` and `i915_mock_subtests()`. It directly validates the shmem helper API used by broader GT firmware code.

## Risks
Coverage is intentionally narrow: it does not test partial offsets, writes, object-backed creation, `iosys_map` copies, or mapping failure paths. A regression in those paths could pass this test.

## Test/Build Signals
Build signal is successful mock selftest compilation. Runtime signal is `shmem_utils_mock_selftests()` returning zero; failures identify read errors or mismatched copied data.

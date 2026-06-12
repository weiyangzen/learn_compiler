# Research: sources/linux/tools/testing/memblock/tests/alloc_api.c

## Purpose
This file is the memblock self-test suite for `memblock_alloc()` and `memblock_alloc_raw()`. It exercises allocation placement, reservation merging, insufficient-space failures, and zeroing behavior in both top-down and bottom-up allocation modes using the dummy physical memory harness from `common.c`.

## Important APIs/data structures
- `memblock_alloc_checks()` is the public runner declared in `alloc_api.h`; it runs the suite once for normal zeroing allocation and once for raw allocation.
- `run_memblock_alloc()` dispatches to `memblock_alloc()` or `memblock_alloc_raw()` based on the file-global `alloc_test_flags`.
- `get_memblock_alloc_name()` supplies verbose prefixes for normal versus raw runs.
- Test cases inspect `memblock.reserved.regions[]`, `memblock.reserved.cnt`, and `memblock.reserved.total_size` directly.
- `struct region` from `common.h` is used as a compact expected-region description.

## Control flow
`memblock_alloc_checks()` calls `memblock_alloc_checks_internal(TEST_F_NONE)` and `memblock_alloc_checks_internal(TEST_F_RAW)`. The internal runner resets attributes, allocates dummy backing memory, then invokes scenario wrappers such as `alloc_simple_check()`, `alloc_disjoint_check()`, `alloc_before_check()`, `alloc_after_check()`, `alloc_second_fit_check()`, `alloc_small_gaps_check()`, `alloc_in_between_check()`, and failure cases. The wrappers run direction-specific implementations under `run_top_down()` and `run_bottom_up()` when both placement directions matter.

## Dependencies
The file depends on `alloc_api.h`, `common.h`, Linux memblock APIs, size constants such as `SZ_2` and `SZ_512`, `SMP_CACHE_BYTES`, and assertion/prefix helpers. It assumes `setup_memblock()` installs one valid memory region backed by the dummy heap allocation.

## Integration points
This suite is consumed by the memblock test executable through `memblock_alloc_checks()`. It shares `TEST_F_RAW` semantics with `common.h` and uses common verbose reporting so the runner can present normal and raw variants as separate function groups.

## Risks
The tests directly rely on memblock's internal reserved-region ordering and merge behavior, so implementation changes that preserve public allocation semantics but alter internal storage can break assertions. Raw allocation content checks depend on `fill_memblock()` having prefilled dummy memory with nonzero bytes. Pointer-to-physical casts also assume the test process' malloc buffer is treated as the fake physical address space.

## Test/build signals
Passing signals are assertion success and optional verbose `ksft_test_result_pass()` output. Important failure signals include `NULL` allocation where space is expected, non-`NULL` allocation in full or no-memory cases, wrong reserved region base/size/count/total, and incorrect zeroing behavior between normal and raw allocation.

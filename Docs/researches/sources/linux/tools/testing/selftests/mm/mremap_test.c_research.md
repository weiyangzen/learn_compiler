# Research: sources/linux/tools/testing/selftests/mm/mremap_test.c

## Purpose
This file is a broad functional and performance test for `mremap()`. It validates remapping across many source/destination alignments, expected failure cases, VMA merge behavior after expansion, multi-VMA moves and shrinks, `MREMAP_DONTUNMAP`, userfaultfd-invalid ranges, and optional large-region performance comparisons.

## Important APIs/data structures
`struct config` describes source alignment, destination alignment, region size, overlap expectation, and destination preamble size. `struct test` combines a config with an expected outcome. Helpers include `get_source_mapping()`, `is_remap_region_valid()`, proc maps queries, `remap_region()`, and multi-VMA pattern validators. Tests use `mmap()`, `munmap()`, `mremap()`, `/proc/self/maps`, `/proc/sys/vm/mmap_min_addr`, optional userfaultfd ioctls, and kselftest reporting.

## Control flow
`main()` parses `-t` validation threshold and `-p` random seed, precomputes random data, builds fixed test-case arrays, sets the plan, and runs alignment tests through `run_mremap_test_case()`. It then opens `/proc/self/maps` and runs expansion, corruption, multi-VMA, DONTUNMAP, and userfaultfd-invalid scenarios. If validation covers at least 1 GiB, it also runs performance cases for PTE/PMD/PUD-aligned 1 GiB regions.

## Dependencies
The file depends on Linux `mremap` flags, `MAP_FIXED_NOREPLACE`, procfs maps and sysctl access, optional `__NR_userfaultfd`, and enough virtual address space for 2 GiB test mappings. It uses only local helpers and kselftest.

## Integration points
It is a standalone mm selftest and one of the main userspace coverage points for remap behavior. It exercises both data preservation and VMA layout effects, with kselftest results for each named case.

## Risks
Large virtual mappings can fail on constrained systems. Random data validation depends on deterministic seed reuse; callers should capture the printed seed for reproducibility. Some code paths intentionally move over fixed destinations, so cleanup ordering matters. Optional userfaultfd tests may skip under restricted policy.

## Test/build signals
The plan includes 15 core remap cases, two expansion tests, nine miscellaneous tests, and optionally three performance tests. Expected invalid cases report xfail when `mremap()` fails as intended; unexpected failures increment the final failure count.

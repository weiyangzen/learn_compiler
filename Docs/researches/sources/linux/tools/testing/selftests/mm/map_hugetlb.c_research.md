# Research: sources/linux/tools/testing/selftests/mm/map_hugetlb.c

## Purpose
This program is a hugetlb mmap smoke test. It maps a hugetlb-backed range, writes a byte pattern across it, reads the pattern back, and unmaps with hugepage-aligned length.

## Important APIs/data structures
The key APIs are `mmap()` with `MAP_HUGETLB`, `munmap()`, `default_huge_page_size()` from `vm_util.h`, and kselftest reporting. Command-line arguments optionally override allocation length in MiB and the hugepage shift encoded through `MAP_HUGE_SHIFT`/`MAP_HUGE_MASK`.

## Control flow
`main()` chooses a default 256 MiB length, adjusts it to at least the default hugepage size, parses optional arguments, maps anonymous private hugetlb memory, prints the returned address, reads the initial word, writes incrementing byte values, verifies the values, unmaps, and finishes the one-result kselftest plan.

## Dependencies
The test requires configured hugetlb pages large enough for the requested mapping. It depends on Linux hugetlb mmap flags and the shared `vm_util.h` helper for default hugepage size.

## Integration points
It is a standalone mm selftest and can be parameterized by the selftest runner or manually. It exercises the hugetlb subsystem through the normal userspace mmap ABI.

## Risks
The test fails rather than skips when no hugepages are reserved. Large default allocation size can make it unsuitable for minimal systems. The byte-by-byte write/read loops are intentionally simple but expensive for large ranges.

## Test/build signals
Build requires kernel UAPI definitions for hugetlb flags. Runtime pass is one kselftest result, `Read correct data`, followed by successful `munmap()`.

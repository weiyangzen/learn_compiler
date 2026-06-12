# Research: sources/linux/tools/testing/selftests/cgroup/test_hugetlb_memcg.c

## Purpose
This selftest verifies that hugetlb memory is accounted to the memory cgroup as huge pages are faulted and released, rather than when huge pages are merely reserved or mapped.

## Important APIs/Data Structures
Key helpers are `get_hugepage_size()`, `set_file()`, `set_nr_hugepages()`, `check_first()`, `write_data()`, `hugetlb_test_program()`, and `test_hugetlb_memcg()`. Constants define an 8 MiB `MAP_HUGETLB` mapping with read/write protection.

## Control Flow
`main()` checks the `memory_hugetlb_accounting` mount option, requires 2 MiB huge pages, locates cgroup v2, and runs one test. The child program sets `nr_hugepages`, mmaps an 8 MiB hugetlb range, verifies `memory.current` does not rise until the first read fault, verifies full writes charge about 8 MiB, then unmaps and expects usage to return near the original value.

## Dependencies
The test depends on cgroup v2 memory accounting, hugetlb support, `/proc/meminfo`, `/proc/sys/vm/nr_hugepages`, `MAP_HUGETLB`, and root privileges or sufficient permission to adjust huge page count.

## Integration Points
It uses `proc_mount_contains()` and cgroup helpers from `cgroup_util.c` and reports via kselftest. It complements normal memory controller tests by focusing on hugetlb-backed mappings.

## Risks
It mutates global `nr_hugepages` and assumes 2 MiB huge page size. Systems without hugetlb accounting, without enough huge pages, or with different huge page size skip or fail. Memory deltas are approximate and use tolerance checks.

## Test/Build Signals
The single kselftest case prints pass/fail/skip for `test_hugetlb_memcg`. Skip signals include disabled hugetlb accounting, non-2 MiB huge pages, or missing cgroup v2.

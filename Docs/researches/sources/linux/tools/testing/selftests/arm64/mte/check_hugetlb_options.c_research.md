# Research: sources/linux/tools/testing/selftests/arm64/mte/check_hugetlb_options.c

## Purpose
Validates MTE behavior on hugetlb mappings, including tag insertion, tag checking with PSTATE.TCO on/off, clearing `PROT_MTE`, and child tag inheritance.

## Important APIs/Data Structures
Helpers read hugepage size and allocation state from `/proc/meminfo`, write `/proc/sys/vm/nr_hugepages`, and run checks: `check_child_tag_inheritance()`, `check_mte_memory()`, `check_hugetlb_memory_mapping()`, `check_clear_prot_mte_flag()`, and `check_child_hugetlb_memory_mapping()`. Uses `TAG_CHECK_ON` and `TAG_CHECK_OFF` labels for expected tag-check state.

## Control Flow
`main()` runs MTE setup, installs SIGBUS/SIGSEGV handlers, allocates two huge pages through sysctl, verifies hugetlb availability, probes whether `PROT_MTE | MAP_HUGETLB` works, and skips if not. It then sets a 12-test plan, toggles PSTATE.TCO, runs private hugetlb mapping checks under sync/async/none modes and mmap/mprotect allocation paths, verifies clearing `PROT_MTE` does not disable tag behavior unexpectedly, tests fork inheritance, restores MTE setup, frees huge pages, and reports counts.

## Dependencies
Depends on hugepage sysctl permissions, hugetlb kernel support, MTE common utilities, signal handling, and kselftest.

## Integration Points
Extends MTE coverage from normal pages to hugetlb mappings and system-wide hugepage configuration.

## Risks
The test mutates `/proc/sys/vm/nr_hugepages`, which can affect the host and may require privileges. Early failure after allocation can skip `free_hugetlb()` in some paths. Hugetlb availability and page size are environment-sensitive.

## Test/Build Signals
Skips if `PROT_MTE` is not supported with `MAP_HUGETLB`; otherwise reports 12 planned cases and returns pass on zero failures.

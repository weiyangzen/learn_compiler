# Research: sources/linux/tools/testing/selftests/mm/ksm_functional_tests.c

**Purpose:** This selftest validates functional Kernel Samepage Merging behavior, including unmerge paths, zero-page accounting, userfaultfd write-protect interaction, and the process-wide `PR_SET_MEMORY_MERGE` API.

**Important APIs/data structures:** `enum ksm_merge_mode` selects merge activation by prctl, madvise, or preexisting process state. Global fds reference KSM sysfs controls, `/proc/self/mem`, and pagemap. Helpers include `range_maps_duplicates()`, `__mmap_and_merge_range()`, `mmap_and_merge_range()`, `start_ksmd_and_set_frequency()`, and `stop_ksmd_and_restore_frequency()`.

**Control flow:** `main()` initializes file handles and page size, then runs tests for `MADV_UNMERGEABLE`, zero-page unmerge accounting, discarded pages, userfaultfd write-protected merged pages, prctl set/get, fork inheritance, fork-exec inheritance through `ksm_fork_exec_child`, prctl-based unmerge, PROT_NONE pages, and fork KSM page count. Each test creates mergeable mappings, runs KSM, inspects pagemap or ksm stats, and reports kselftest results.

**Dependencies:** Requires KSM sysfs, pagemap access, `PR_SET_MEMORY_MERGE` support for prctl paths, optional userfaultfd WP support, and the companion fork-exec child binary.

**Integration points:** It covers KSM sysfs control, madvise, prctl inheritance, fork/exec, userfaultfd, pagemap, and `/proc/self/ksm_stat`.

**Risks:** Global KSM settings are modified and restored. Unsupported prctl, userfaultfd, or proc files produce skips. Pagemap restrictions can affect duplicate detection.

**Test/build signals:** Uses explicit kselftest result calls per scenario; final exit status reflects accumulated failures.

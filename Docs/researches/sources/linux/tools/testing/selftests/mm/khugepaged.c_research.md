# Research: sources/linux/tools/testing/selftests/mm/khugepaged.c

**Purpose:** This large selftest validates transparent huge page collapse by both khugepaged and explicit `MADV_COLLAPSE` across anonymous, file, and shmem mappings.

**Important APIs/data structures:** `struct mem_ops` abstracts setup, faulting, hugepage checks, and cleanup for anon/file/shmem. `struct collapse_context` selects khugepaged polling or madvise collapse. `struct file_info` records filesystem layout. Helpers save/restore THP settings, inspect `/proc/self/smaps`, allocate aligned regions, validate memory, induce swap, and retry `MADV_COLLAPSE`.

**Control flow:** `main()` parses test type, saves global THP settings, configures khugepaged, then runs a matrix of collapse scenarios using macros near the end of the file. Scenarios include full collapse, empty ranges, single PTE, `max_ptes_none`, swap-in, compound pages, forked mappings, shared pages, existing THPs, and retracted page tables. Each scenario allocates memory through the selected `mem_ops`, faults or manipulates selected subranges, triggers collapse, verifies hugepage state, and validates contents.

**Dependencies:** Requires THP sysfs controls, `/proc/self/smaps`, optional swap, filesystem support for file/shmem collapse, and kselftest-style exit reporting implemented locally.

**Integration points:** It bridges THP policy settings, khugepaged scanning, `MADV_COLLAPSE`, VMA types, fork/COW, and page-table accounting.

**Risks:** Global THP settings are modified and must be restored. Results are sensitive to filesystem type, swap availability, hugepage size, and kernel THP configuration.

**Test/build signals:** The program prints pass/fail/skip messages and uses `exit_status`; no kselftest harness plan is used.

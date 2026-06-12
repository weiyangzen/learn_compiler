# Research: sources/linux/tools/testing/selftests/mm/hugetlb_madv_vs_map.c

**Purpose:** This race test verifies that a HugeTLB page being recycled by `MADV_DONTNEED` cannot be simultaneously allocated by another mapping while still in use.

**Important APIs/data structures:** Global `mmap_size` and `huge_ptr` hold the default hugepage mapping. Three thread functions implement the race: `madv()` repeatedly discards the mapping, `touch()` writes to it, and `map_extra()` repeatedly tries to allocate another HugeTLB page.

**Control flow:** `main()` requires exactly one free hugepage, maps that page, starts the three threads, joins them, and treats any successful allocation by `map_extra()` as failure. The loop repeats ten times and unmaps between attempts.

**Dependencies:** Requires pthreads, HugeTLB support, exactly one free HugeTLB page, `vm_util.h`, and kselftest return codes.

**Integration points:** It targets HugeTLB reservation/free accounting and races between `madvise(MADV_DONTNEED)`, page faults, and new hugepage mappings.

**Risks:** The test depends on a very specific hugepage pool state and is race sensitive. It returns kselftest codes directly rather than using a full plan.

**Test/build signals:** Exit `KSFT_PASS` means no extra allocation succeeded across the race loop; `KSFT_SKIP` is returned when the hugepage count precondition is not met.

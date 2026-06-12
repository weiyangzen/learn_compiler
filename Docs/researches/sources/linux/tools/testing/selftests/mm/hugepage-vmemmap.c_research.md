# Research: sources/linux/tools/testing/selftests/mm/hugepage-vmemmap.c

**Purpose:** This test verifies HugeTLB vmemmap metadata by checking that the mapped huge page has correct head and tail page flags, including configurations where hugetlb vmemmap optimization is enabled.

**Important APIs/data structures:** It defines flag masks for `PAGE_COMPOUND_HEAD`, `PAGE_COMPOUND_TAIL`, and `PAGE_HUGE`, reads `/proc/self/pagemap` to derive a PFN, and reads `/proc/kpageflags` to validate page flags. `pagesize` and `maplength` track base and huge page sizes.

**Control flow:** `main()` determines the default huge page size, maps one private anonymous HugeTLB page, writes the range to force allocation, converts the start address to a PFN, checks the head page flags, then checks every base-page tail entry until the hugepage length is covered. It finally unmaps with a hugepage-aligned length.

**Dependencies:** Requires HugeTLB pages, proc pagemap access, `/proc/kpageflags` access, and `vm_util.h` size helpers.

**Integration points:** This bridges userspace HugeTLB mappings to kernel page-flag accounting and vmemmap metadata representation.

**Risks:** PFN and kpageflags access may require privileges. Incorrect assumptions about page flag bit definitions or restricted procfs settings can cause failure.

**Test/build signals:** It returns zero on successful flag validation; failures print the invalid head or tail flag word.

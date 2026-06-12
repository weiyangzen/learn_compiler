# Research: sources/linux/tools/testing/selftests/mm/hugetlb_fault_after_madv.c

**Purpose:** This race test checks that faulting a HugeTLB page while another thread repeatedly applies `MADV_DONTNEED` does not produce a SIGBUS.

**Important APIs/data structures:** Global `huge_ptr` and `huge_page_size` identify the single mapped HugeTLB page. A `sigjmp_buf` and `sigbus_triggered` flag let the write thread recover from SIGBUS. Thread functions are `touch()` and `madv()`.

**Control flow:** `main()` registers a SIGBUS handler, detects default hugepage size, requires exactly one free hugepage, then loops up to 10000 times. Each iteration maps one private anonymous HugeTLB page, starts one thread that repeatedly calls `madvise(MADV_DONTNEED)` and another that writes the first byte, joins both, and unmaps. The final kselftest result asserts that no SIGBUS was observed.

**Dependencies:** Requires pthreads, signal handling, one and only one free HugeTLB page, `vm_util.h`, and kselftest helpers.

**Integration points:** It stresses HugeTLB fault, reservation, and `MADV_DONTNEED` synchronization.

**Risks:** The exact-one-free-page precondition makes the test easy to skip. Race reproduction is probabilistic; passing reduces but does not eliminate risk.

**Test/build signals:** Single kselftest result `SIGBUS behavior`; failure count controls final exit status.

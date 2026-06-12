# Research: sources/linux/tools/testing/selftests/mm/hugetlb-madvise.c

**Purpose:** This test validates `MADV_DONTNEED` and `MADV_REMOVE` semantics for HugeTLB anonymous and file mappings, including alignment/error handling and expected free-hugepage accounting.

**Important APIs/data structures:** Global `huge_page_size` and `base_page_size` guide alignment checks. `write_fault_pages()` and `read_fault_pages()` fault pages in. `validate_free_pages()` compares observed free huge pages with expected counts. It uses `memfd_create(MFD_HUGETLB)`, `fallocate`, `mmap`, `madvise`, and `munmap`.

**Control flow:** `main()` ensures a default huge page size and at least `MIN_FREE_PAGES`, creates a HugeTLB memfd, and runs scenarios for invalid address/length, unaligned start, rounded length, anonymous private `MADV_DONTNEED`, private file mappings, shared file mappings, hole punching, and shared/private aliasing. Each step validates free-page count transitions.

**Dependencies:** Requires at least 20 free HugeTLB pages, `vm_util.h`, kselftest constants, and kernel support for HugeTLB memfd and `MADV_REMOVE`.

**Integration points:** It tests MM advisory operations against hugetlb reservation/allocation accounting and file-backed private COW behavior.

**Risks:** Strict free-page accounting makes the test sensitive to concurrent hugepage users. Comments document historically expected but not ideal behavior when hole punching frees private pages.

**Test/build signals:** Success is process exit zero; mismatched accounting or unexpected madvise success/failure exits with failure.

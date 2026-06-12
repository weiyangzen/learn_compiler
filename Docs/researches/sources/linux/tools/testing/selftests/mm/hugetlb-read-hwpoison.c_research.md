# Research: sources/linux/tools/testing/selftests/mm/hugetlb-read-hwpoison.c

**Purpose:** This regression test checks `read()` behavior on HugeTLB files before and after a subpage is marked hardware poisoned.

**Important APIs/data structures:** `enum test_status` distinguishes passed, failed, and skipped. Helpers create a HugeTLB memfd, fill a mapping in chunks, verify read buffers, and perform full or seeked reads. It uses `MADV_HWPOISON` on a base-page-sized region inside a huge page.

**Control flow:** `main()` iterates chunk sizes from half a base page to four base pages. For each size it creates a HugeTLB memfd, runs a baseline read test, runs a read from the beginning after poisoning, then runs a seek-then-read that skips beyond the poisoned area. Each test truncates the file to the hugepage size, maps it shared/populated, initializes chunk values, reads through the fd, and verifies the total bytes read and data pattern.

**Dependencies:** Requires HugeTLB memfd support, `HUGETLBFS_MAGIC`, `MADV_HWPOISON` permission/support, mmap, lseek/read, and kselftest array helpers.

**Integration points:** It validates VFS read paths for hugetlbfs mappings when memory failure state is present.

**Risks:** Hardware-poison injection is privileged or kernel-config dependent. Chunk-size expectations rely on base page and hugepage layout.

**Test/build signals:** Any failed subtest returns `-1`; printed status strings identify baseline, HWPOISON, and seeked HWPOISON outcomes.

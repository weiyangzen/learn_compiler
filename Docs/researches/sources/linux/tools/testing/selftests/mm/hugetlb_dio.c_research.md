# Research: sources/linux/tools/testing/selftests/mm/hugetlb_dio.c

**Purpose:** This test checks that direct I/O writes using a HugeTLB user buffer do not leak pinned huge pages after the write completes and the mapping is unmapped.

**Important APIs/data structures:** `get_dio_alignment()` queries `statx(..., STATX_DIOALIGN)`. `check_dio_alignment()` skips cases that cannot reach the DIO path because offset or length violates device alignment. `run_dio_using_hugetlb()` maps one hugepage buffer, writes a selected slice to an `O_DIRECT` temp file, unmaps, and compares free hugepage counts.

**Control flow:** `main()` verifies at least one free hugepage, opens an unnamed `O_TMPFILE | O_DIRECT` file under `/tmp`, obtains DIO alignment, sets a four-case plan, and runs aligned/unaligned start and end combinations relative to base page size.

**Dependencies:** Requires HugeTLB pages, `O_TMPFILE`, `O_DIRECT`, `statx`, `vm_util.h`, and kselftest. The backing filesystem must support direct I/O sufficiently for the tested alignment.

**Integration points:** It links VFS direct I/O, GUP page pinning, HugeTLB allocation, and unpin/free accounting.

**Risks:** Filesystem DIO alignment can skip some cases. Concurrent hugepage use can invalidate free-page comparisons.

**Test/build signals:** Four planned kselftest results either pass the free-page equality check or skip due to DIO alignment.

# Research: sources/linux/tools/testing/selftests/mm/hugepage-shm.c

**Purpose:** This example-style test validates SysV shared memory backed by HugeTLB pages using `SHM_HUGETLB`.

**Important APIs/data structures:** It uses `shmget`, `shmat`, `shmdt`, and `shmctl(IPC_RMID)` with a fixed `LENGTH` of 256 MiB. The test writes and verifies a byte pattern over the attached segment.

**Control flow:** `main()` creates a shared memory segment with key `2`, size `LENGTH`, `SHM_HUGETLB`, and read/write permissions. It attaches the segment, writes every byte, verifies every byte, detaches, marks the segment for removal, and returns zero on success.

**Dependencies:** Requires enough HugeTLB pages and SysV shared memory limits large enough for the segment. The source comments mention `shmmax` and `shmall` as common runtime requirements.

**Integration points:** It exercises the SysV shared memory HugeTLB allocation path rather than memfd or hugetlbfs file mappings.

**Risks:** The fixed key can collide with existing segments. Lack of huge pages or low shm limits causes early failure. This file does not use kselftest result helpers.

**Test/build signals:** Process exit code is the signal: zero means create, attach, fill, verify, detach, and remove all succeeded.

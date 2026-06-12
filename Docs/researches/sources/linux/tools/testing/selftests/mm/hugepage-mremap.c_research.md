# Research: sources/linux/tools/testing/selftests/mm/hugepage-mremap.c

**Purpose:** This selftest exercises `mremap()` on HugeTLB mappings, including a path intended to trigger PMD sharing and unshare behavior.

**Important APIs/data structures:** It uses `memfd_create(MFD_HUGETLB)`, `mmap` with `MAP_HUGETLB | MAP_SHARED | MAP_POPULATE`, `mremap`, and userfaultfd registration helpers. `write_bytes()` and `read_bytes()` validate mapping contents after remap.

**Control flow:** `main()` accepts an optional length in MiB, creates a HugeTLB memfd, maps the same file twice at suggested high addresses, maps a destination anonymous shared region, registers a userfaultfd range, then moves the HugeTLB mapping to the destination using `MREMAP_MAYMOVE | MREMAP_FIXED`. It writes and reads back data, unmaps, and checks that a later invalid `mremap()` fails.

**Dependencies:** Requires HugeTLB pages, userfaultfd support/permissions, `vm_util.h` for `uffd_register`, kselftest helpers, and architecture/address-space compatibility with the suggested addresses.

**Integration points:** It tests interaction between HugeTLB VMAs, PMD sharing, `mremap`, fixed remapping, populated mappings, and userfaultfd registration.

**Risks:** Userfaultfd policy can skip the test; hugepage scarcity or fixed-address conflicts can fail setup. The suggested addresses are heuristic.

**Test/build signals:** Emits one kselftest result after data verification; expected failure of the final invalid `mremap()` is part of success.

# Research: sources/linux/tools/testing/selftests/mm/gup_longterm.c

**Purpose:** This selftest exercises long-term GUP and pinning behavior on file-backed mappings, especially the rule that writable long-term pins of shared mappings are only safe on selected filesystems.

**Important APIs/data structures:** The central enum is `test_type`, covering read-only, read-write, fast GUP, and optional `io_uring` fixed-buffer registration. `struct test_case` maps descriptions to small wrappers. `do_test()` drives `mmap`, `mprotect`, `PIN_LONGTERM_TEST_START`, and `PIN_LONGTERM_TEST_STOP` through `/sys/kernel/debug/gup_test`.

**Control flow:** `main()` detects base page size and hugetlb sizes, opens debugfs `gup_test`, sets a kselftest plan from the number of test cases and backing types, then runs every case against memfd, `tmpfile()`, local `mkstemp()` files, and each detected hugetlb memfd size. `do_test()` truncates and fallocates the file, maps it shared or private, faults it in, optionally makes it read-only, and checks ioctl or `io_uring` results against filesystem expectations.

**Dependencies:** It uses `local_config.h`, `mm/gup_test.h`, `vm_util.h`, kselftest helpers, debugfs, memfd, hugetlbfs, and optionally liburing.

**Integration points:** The file connects user-space kselftests to kernel GUP/pinning ioctls and filesystem long-term pin policy.

**Risks:** Unknown filesystems are skipped for shared writable pins. Missing debugfs, insufficient huge pages, unsupported fallocate, memlock limits, or old kernels can produce skips.

**Test/build signals:** It reports one kselftest result per test/backing combination; build may conditionally include `io_uring` cases.

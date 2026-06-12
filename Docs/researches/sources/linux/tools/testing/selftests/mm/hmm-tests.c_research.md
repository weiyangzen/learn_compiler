# Research: sources/linux/tools/testing/selftests/mm/hmm-tests.c

**Purpose:** This kselftest validates heterogeneous memory management behavior using the kernel `test_hmm` device. It covers device-private and device-coherent memory migration, mirrored reads/writes, faults, snapshots, GUP interactions, huge pages, and copy-on-write cases.

**Important APIs/data structures:** Fixtures `hmm` and `hmm2` open `/dev/hmm_dmirror*` devices. `struct hmm_buffer` tracks user buffers. Helpers include `hmm_dmirror_cmd()`, `hmm_migrate_sys_to_dev()`, `hmm_migrate_dev_to_sys()`, `hmm_create_file()`, random sleep utilities, and `gup_test_exec()`. It uses UAPI structs and commands from `lib/test_hmm_uapi.h` and `mm/gup_test.h`.

**Control flow:** Fixture setup opens one or two device variants. Tests allocate anonymous, file, hugetlbfs, or mixed mappings, initialize page patterns, issue mirror/migration ioctls, and verify contents or expected fault behavior. Later tests combine HMM with `mprotect`, fork, COW, GUP-fast/long-term pinning, partial unmap/remap, huge zero/empty/free pages, error paths, and benchmark helpers.

**Dependencies:** Requires the `test_hmm` kernel module/device nodes, HMM kernel configuration, kselftest harness, pthreads, mmap, userfault-style page fault behavior, and optional debugfs GUP support.

**Integration points:** It validates contracts between userspace VMAs, migration entries, device memory, GUP, and the HMM mirror driver.

**Risks:** Device node availability and kernel config dominate skip/failure behavior. Tests are sensitive to page size, hugetlb availability, THP behavior, and race timing.

**Test/build signals:** Built as a kselftest harness binary with many `TEST_F` cases; success requires content preservation and expected ioctl/fault outcomes across both device variants.

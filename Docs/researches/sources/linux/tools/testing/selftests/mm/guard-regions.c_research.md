# Research: sources/linux/tools/testing/selftests/mm/guard-regions.c

**Purpose:** This kselftest validates the `MADV_GUARD_INSTALL` and `MADV_GUARD_REMOVE` user ABI across anonymous, shmem, and file-backed mappings. It checks that guard markers block access, survive or disappear across VM operations as intended, and are reported through pagemap interfaces.

**Important APIs/data structures:** The main fixture is `guard_regions` with variants for `BACKING_ANON`, `BACKING_SHMEM`, and `BACKING_FILE`. Helpers include `mmap_()`, signal guarded `try_access_buf()`, pattern helpers, `local_fs_has_sane_mmap()`, and wrappers around `userfaultfd`, `process_madvise`, `PAGEMAP_SCAN`, memfd seals, and THP settings. It depends on `vm_util.h`, `thp_settings.h`, `kselftest_harness.h`, and pidfd helpers.

**Control flow:** Fixture setup creates a temporary backing file or anonymous context, then each `TEST_F` maps ranges, installs guards, probes reads/writes, and removes guards. Coverage includes multi-VMA ranges, `munmap`, `mprotect`, VMA split/merge, `MADV_DONTNEED`, `mlock`, `mremap`, fork/COW/wipe-on-fork, `MADV_FREE`, populate, cold/pageout, userfaultfd, file-private mappings, readonly files, truncation, hole punch, memfd seals, zero page, pagemap, collapse, and smaps.

**Dependencies:** Requires kernel support for guard-region madvise constants, proc pagemap features, optional userfaultfd permissions, THP controls, and filesystems with predictable mmap semantics.

**Integration points:** It is a broad ABI regression test for MM VMA metadata, page faults, file mappings, fork inheritance, pagemap reporting, and reclaim/population paths.

**Risks:** Environment-dependent skips are common: userfaultfd policy, readonly THP, filesystem behavior, and kernel configuration can affect individual cases. Signal-based access probing must remain isolated from unrelated faults.

**Test/build signals:** Built as a kselftest harness binary. Passing means each fixture variant either satisfies the guard-region invariant or explicitly skips unsupported backing-specific behavior.

# Research: sources/linux/tools/testing/selftests/mm/hugetlb-soft-offline.c

**Purpose:** This test verifies HugeTLB behavior for `MADV_SOFT_OFFLINE` when `/proc/sys/vm/enable_soft_offline` is enabled and disabled.

**Important APIs/data structures:** `do_soft_offline()` truncates and maps a HugeTLB memfd, touches it, and applies `MADV_SOFT_OFFLINE`. `set_enable_soft_offline()` writes the sysctl through `popen`, while `read_nr_hugepages()` reads the size-specific `nr_hugepages` sysfs file. `test_soft_offline_common()` compares before/after hugepage counts.

**Control flow:** `main()` declares two kselftest results and runs the common test for enabled and disabled states. The enabled path expects the ioctl-style madvise operation to succeed and reduce `nr_hugepages` by one. The disabled path expects `EOPNOTSUPP` and no count change.

**Dependencies:** Requires HugeTLB memfd support, access to `/proc/sys/vm/enable_soft_offline`, `/sys/kernel/mm/hugepages/.../nr_hugepages`, and enough huge pages to map two hugepage units.

**Integration points:** It joins memory-failure soft-offline policy, hugetlbfs allocation, sysctl configuration, and HugeTLB pool accounting.

**Risks:** The test mutates a global sysctl and does not preserve its prior value. Permission failures or insufficient huge pages cause failure rather than graceful skip in some paths.

**Test/build signals:** Two kselftest results report enabled and disabled behavior.

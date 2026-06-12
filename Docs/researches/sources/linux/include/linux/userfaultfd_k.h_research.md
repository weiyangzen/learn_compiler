# Research: sources/linux/include/linux/userfaultfd_k.h

## Purpose
Declares the kernel-internal userfaultfd interface for page-fault interception, write-protect tracking, minor faults, move/copy/fill operations, and VMA lifecycle integration. It connects mm fault handling with userfaultfd file-descriptor state.

## Important APIs/Data Structures
Key structures include `userfaultfd_ctx` and `vm_uffd_ops`. Important APIs include `handle_userfault`, `mfill_atomic_copy`, `mfill_atomic_zeropage`, `mfill_atomic_continue`, `mfill_atomic_poison`, `mwriteprotect_range`, `uffd_wp_range`, move-pages helpers, VMA registration/release helpers, unmap/mremap/dup hooks, and inline tests for missing, write-protect, minor, armed, and marker states.

## Control Flow
When a registered VMA faults, mm code calls `handle_userfault` with a reason. Userspace resolves faults through atomic fill/continue/poison or write-protect ioctls. VMA duplication, mremap, unmap, and release paths prepare event lists and complete notifications so userfaultfd state follows mapping changes.

## Dependencies
Under `CONFIG_USERFAULTFD` it includes userfaultfd uapi, fcntl, mm, swap, leafops, pgtable UFFD helpers, and hugetlb helpers. The disabled path provides conservative stubs returning SIGBUS, false, or no-op behavior.

## Integration Points
Integrated deeply with mm fault handling, VMA flags, page table markers, hugetlb, filemap-backed memory, mremap/unmap paths, fork duplication, and userfaultfd syscall/ioctl code.

## Risks
Lock ordering among waitqueues is documented and must be respected to avoid deadlocks. Page-table marker handling, huge PMD sharing, and fault-around disablement are subtle and security-sensitive. Disabled stubs change behavior, so callers must not assume userfaultfd support is present.

## Test/Build Signals
Build signals include both userfaultfd-enabled and disabled kernels. Runtime tests should cover missing, minor, write-protect, async WP, huge pages, file-backed mappings, fork, mremap, unmap, move, poison, and teardown races.

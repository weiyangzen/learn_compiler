# Research: sources/linux/fs/userfaultfd.c

## Purpose
`userfaultfd.c` implements the kernel side of the `userfaultfd(2)` interface and `/dev/userfaultfd` creation path. It lets userspace register virtual memory ranges and receive page-fault, fork, remap, remove, and unmap events, then resolve faults through ioctls such as copy, zeropage, continue, move, write-protect, poison, and wake. The file bridges memory-management fault handling with an anonymous file descriptor protocol.

## Important APIs/data structures
Core state is held in `struct userfaultfd_ctx`, allocated from `userfaultfd_ctx_cachep` and referenced by VMAs through `vm_userfaultfd_ctx`. Local helper structs include `userfaultfd_wait_queue` for queued `uffd_msg` events, `userfaultfd_fork_ctx` for fork duplication, `userfaultfd_unmap_ctx` for deferred unmap notifications, and `userfaultfd_wake_range` for range wakeups. Public kernel hooks exported from this file include `handle_userfault()`, `dup_userfaultfd*()`, `mremap_userfaultfd_*()`, `userfaultfd_remove()`, `userfaultfd_unmap_*()`, `userfaultfd_wp_unpopulated()`, and `userfaultfd_wp_async()`. The userspace ABI is exposed through `userfaultfd_fops`, `UFFDIO_*` ioctl handling, the `userfaultfd` syscall, and `USERFAULTFD_IOC_NEW` on the misc device.

## Control flow
Initialization registers the misc device, creates the context slab cache, and optionally registers `/proc/sys/vm/unprivileged_userfaultfd`. `new_userfaultfd()` validates flags, creates a context, pins the current `mm`, and returns an anonymous inode file. `UFFDIO_API` initializes feature bits; later ioctls register VMA ranges, unregister them, resolve pending faults, or manipulate write-protection.

The page-fault path enters `handle_userfault()`, builds a pagefault `uffd_msg`, queues it on `fault_pending_wqh`, drops the fault lock, wakes poll waiters, and sleeps until the manager resolves the fault or the context is released. `userfaultfd_ctx_read()` moves faults from pending to in-progress queues and copies messages to readers; event queues handle fork/remap/remove/unmap completion handshakes. Resolution ioctls call MM helpers such as `mfill_atomic_copy()`, `mfill_atomic_zeropage()`, `mfill_atomic_continue()`, `mwriteprotect_range()`, `mfill_atomic_poison()`, and `move_pages()`, then optionally call `wake_userfault()`.

## Dependencies
The implementation depends heavily on `linux/userfaultfd_k.h`, MM page-table helpers, hugetlb support, anonymous inodes, poll/waitqueue APIs, mmap locking, capability checks, sysctl, and miscdevice registration. Architecture and config gates affect minor-fault support, write-protect markers, hugetlb behavior, proc fdinfo, and compatibility ioctl dispatch.

## Integration points
MM code calls the registration, fault, fork, remap, unmap, and remove helpers while manipulating VMAs. Userspace integrates through the syscall or misc-device ioctl, reads `struct uffd_msg` messages, and calls `UFFDIO_*` commands. `/proc/<pid>/fdinfo` reports pending and total faults plus negotiated API data when procfs is enabled.

## Risks
The main risks are concurrency and lifetime bugs across mmap locks, waitqueues, stack-allocated wait entries, refcounts, and context release. Races with VMA changes return `-EAGAIN` for atomic operations. Incorrect memory barriers around page-table updates and waitqueue checks could miss wakeups. Feature negotiation must reject unsupported bits, and range validation must prevent overflow, non-page-aligned ranges, and cross-mm moves. Privilege controls are security-sensitive because kernel-mode fault handling is restricted to privileged or sysctl-enabled callers.

## Test/build signals
Build coverage comes from `CONFIG_USERFAULTFD`, `CONFIG_HUGETLB_PAGE`, `CONFIG_HAVE_ARCH_USERFAULTFD_MINOR`, `CONFIG_PROC_FS`, and syscall/misc-device availability. Runtime signals include userfaultfd selftests for missing, minor, write-protect, async WP, fork/remap/unmap events, hugetlb/shmem modes, nonblocking poll/read semantics, and close/unregister wakeups. Error paths should be exercised for unsupported features, invalid ranges, mmap changes, missing permissions, and released contexts.

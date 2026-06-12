# Research: sources/linux/mm/memfd.c

## Purpose

`memfd.c` implements the `memfd_create()` syscall support and memfd file sealing logic shared by tmpfs/shmem and hugetlb-backed memfds. It allocates anonymous in-memory files, validates creation flags including exec/noexec policy, applies security initialization, supports `fcntl(F_ADD_SEALS/F_GET_SEALS)`, and protects write-sealed files from writable mappings and long-term pinned folios.

## Important APIs/Data Structures

- Public entry points:
  - `SYSCALL_DEFINE2(memfd_create, uname, flags)`: user syscall entry.
  - `memfd_alloc_file(const char *name, unsigned int flags)`: creates a shmem or hugetlb memfd file object.
  - `memfd_add_seals(struct file *file, unsigned int seals)`: adds immutable file seals.
  - `memfd_get_seals(struct file *file)`: returns current seal mask.
  - `memfd_fcntl(struct file *file, unsigned int cmd, unsigned int arg)`: dispatches sealing fcntls.
  - `memfd_check_seals_mmap(struct file *file, vm_flags_t *vm_flags_ptr)`: rejects or downgrades shared writable mappings when write seals exist.
  - `memfd_alloc_folio(struct file *memfd, pgoff_t idx)`: helper for GUP/memfd pinning to instantiate missing folios.
- Important constants:
  - `MEMFD_TAG_PINNED`: reuses `PAGECACHE_TAG_TOWRITE` as an xarray mark for pinned folio scans.
  - `LAST_SCAN`: bounded retry count for waiting on pinned folios.
  - `F_ALL_SEALS`: all seal bits accepted by `memfd_add_seals()`.
  - `MFD_ALL_FLAGS`: creation flags accepted by `sanitize_flags()`.
  - `MFD_NAME_PREFIX`, `MFD_NAME_MAX_LEN`: enforce the kernel-visible `memfd:` name prefix and maximum user name length.
- Important helpers:
  - `memfd_file_seals_ptr()`: locates the seal word in `SHMEM_I()` or `HUGETLBFS_I()`.
  - `memfd_wait_for_pins()`: tags folios with elevated refs and waits briefly for pins to disappear before allowing `F_SEAL_WRITE`.
  - `check_sysctl_memfd_noexec()`: applies pid namespace `vm.memfd_noexec` policy.
  - `sanitize_flags()`: rejects unknown or contradictory creation flags.
  - `alloc_name()`: copies and prefixes the user-provided name.

## Control Flow

- `memfd_create()`:
  - Calls `sanitize_flags()` to reject unknown bits, invalid `MFD_EXEC | MFD_NOEXEC_SEAL`, and namespace noexec-policy violations.
  - Calls `alloc_name()` to copy the user name after `memfd:` and enforce `NAME_MAX`.
  - Builds fd flags from `MFD_CLOEXEC`.
  - Calls `FD_ADD(fd_flags, memfd_alloc_file(name, flags))`.
- `memfd_alloc_file()`:
  - Creates either a hugetlb file via `hugetlb_file_setup()` or a tmpfs file via `shmem_file_setup()`.
  - Runs `security_inode_init_security_anon()` for anonymous inode LSM setup.
  - Enables seek/read/write file modes and `O_LARGEFILE`.
  - For `MFD_NOEXEC_SEAL`, clears inode execute bits, clears `F_SEAL_SEAL`, and sets `F_SEAL_EXEC`.
  - For `MFD_ALLOW_SEALING`, clears `F_SEAL_SEAL` so future seals can be added.
- `memfd_add_seals()`:
  - Requires `FMODE_WRITE` and a known seal mask.
  - Locks the inode, obtains the seal word, and rejects if `F_SEAL_SEAL` is already set.
  - For new `F_SEAL_WRITE`, denies new writable mappings with `mapping_deny_writable()`, then calls `memfd_wait_for_pins()` to reject files with still-pinned folios. On failure it restores writability.
  - If `F_SEAL_EXEC` is added while the inode has any execute bit, it also adds shrink/grow/write/future-write seals to maintain W^X semantics.
  - ORs the new seals into the existing mask; seals are never removed.
- Pin waiting:
  - `memfd_tag_pins()` drains LRU additions, scans `mapping->i_pages`, and marks folios whose refcount exceeds `folio_expected_ref_count()`.
  - `memfd_wait_for_pins()` repeatedly scans only marked folios, clears marks when refs normalize, sleeps between scans, and returns `-EBUSY` on the final scan if pins remain.
- Mapping checks:
  - `memfd_check_seals_mmap()` reads seals and, if write seals are active, calls `check_write_seal()`.
  - Shared writable mappings are rejected with `-EPERM`; shared read-only mappings have `VM_MAYWRITE` cleared so later `mprotect(PROT_WRITE)` cannot bypass the seal.
- `memfd_alloc_folio()`:
  - For hugetlb memfds, reserves a page, allocates a non-highmem/non-movable huge folio, zeroes and marks it uptodate, serializes insertion with `hugetlb_fault_mutex_table`, adds it to the page cache, assigns the subpool, and returns it unlocked.
  - For normal memfds, delegates to `shmem_read_folio()`.

## Dependencies

- Shmem/tmpfs: `shmem_file_setup()`, `shmem_file()`, `SHMEM_I()`, `shmem_read_folio()`.
- Hugetlbfs when configured: `hugetlb_file_setup()`, `is_file_hugepages()`, `HUGETLBFS_I()`, reservation and page-cache insertion helpers.
- File/VFS/syscall infrastructure: `struct file`, `struct inode`, `FD_ADD`, `inode_lock()`, `mapping_deny_writable()`, `fcntl` commands.
- XArray/page cache: `xa_state`, `xas_for_each()`, xarray marks, folio reference helpers.
- Memory management: LRU drains, folio zeroing, page cache expectations, vm flags.
- Namespace/sysctl policy: pid namespace `vm.memfd_noexec` helpers.
- LSM: anonymous inode security initialization.
- UAPI: `uapi/linux/memfd.h` flags and fcntl seal values.

## Integration Points

- Syscall table reaches this file through `memfd_create`.
- `fcntl()` support reaches `memfd_fcntl()` for `F_ADD_SEALS` and `F_GET_SEALS`.
- `mmap()`/`mprotect()` paths call `memfd_check_seals_mmap()` to enforce write seals.
- GUP/memfd pinning calls `memfd_alloc_folio()` when a folio must be instantiated before pinning.
- LUO memfd preservation code uses `memfd_get_seals()`, `memfd_alloc_file()`, and `memfd_add_seals()` to serialize and restore memfd state.
- Hugetlb and shmem both store seals in filesystem-specific inode metadata, abstracted by `memfd_file_seals_ptr()`.

## Risks

- Seal enforcement depends on ordering: denying new writable mappings must happen before checking existing pins, and failure must call `mapping_allow_writable()`.
- `MEMFD_TAG_PINNED` intentionally reuses a page-cache tag assumed unused by memory-only filesystems; misuse elsewhere would corrupt scan state.
- Refcount-based pin detection is conservative and can report `-EBUSY`; changing expected-ref logic risks permitting write seals while DMA/GUP pins remain.
- `F_SEAL_EXEC` semantics depend on inode mode bits and seal expansion; regressions can break W^X assumptions.
- Sysctl noexec behavior is namespace-sensitive and can return `-EACCES` even for otherwise valid flags.
- Hugetlb allocation has multiple cleanup paths for reservations, page-cache insertion, folio refs, and subpool state.
- Name allocation copies from userspace and must preserve length/termination behavior.

## Test/Build Signals

- Build signals:
  - Compile both with and without `CONFIG_HUGETLB_PAGE`/`CONFIG_HUGETLBFS` and `CONFIG_SYSCTL`.
  - Verify UAPI flag additions update `MFD_ALL_FLAGS`, seal validation, and syscall behavior together.
- Runtime signals:
  - `memfd_create()` tests for unknown flags, hugepage-size encoded flags, `MFD_CLOEXEC`, `MFD_ALLOW_SEALING`, `MFD_NOEXEC_SEAL`, `MFD_EXEC`, and invalid exec/noexec combinations.
  - `vm.memfd_noexec` namespace tests for default flag injection and enforced noexec failures.
  - Seal tests for add/get behavior, `F_SEAL_SEAL`, write seal rejection with existing writable mappings, `VM_MAYWRITE` clearing, and pinned-folio `-EBUSY`.
  - Hugetlb memfd tests for folio allocation, zeroing, page-cache insertion, and reservation cleanup on failure.
  - LSM/security tests should verify anonymous memfd inode initialization remains invoked.

# Research: sources/linux/mm/msync.c

## Purpose

`msync.c` implements the `msync(2)` system call. It validates the requested address range and flags, walks VMAs covering the range, rejects invalidation of locked mappings, and for synchronous shared file mappings calls into the VFS to flush the corresponding file byte ranges.

## Important APIs/Data Structures

- Syscall entry: `SYSCALL_DEFINE3(msync, start, len, flags)`.
- VMA lookup and locking: `mmap_read_lock()`, `mmap_read_unlock()`, and `find_vma()`.
- File flushing: `vfs_fsync_range()`, `get_file()`, and `fput()`.
- Core data structures include `struct mm_struct`, `struct vm_area_struct`, `struct file`, `loff_t` file offsets, and VMA fields `vm_start`, `vm_end`, `vm_pgoff`, `vm_file`, and `vm_flags`.
- Relevant flags are `MS_ASYNC`, `MS_INVALIDATE`, `MS_SYNC`, `VM_LOCKED`, and `VM_SHARED`.

## Control Flow

The syscall strips pointer tags from `start`, rejects unknown flags, unaligned starts, simultaneous `MS_ASYNC` and `MS_SYNC`, length rounding overflow, and empty ranges. It then takes `mmap_read_lock()` and begins scanning at `find_vma(mm, start)`.

For each VMA, it detects unmapped holes. Holes are ignored for traversal but cause the final return to be `-ENOMEM`; if the only requested operation is `MS_ASYNC`, the syscall returns immediately because asynchronous msync no longer starts writeback. If `MS_INVALIDATE` is requested on a `VM_LOCKED` VMA, it returns `-EBUSY`.

For each mapped segment, it translates the virtual range to file offsets using `(start - vm_start) + (vm_pgoff << PAGE_SHIFT)`. If the request includes `MS_SYNC`, the VMA is file-backed, and the mapping is shared, the code pins the file, drops the mmap read lock, calls `vfs_fsync_range(file, fstart, fend, 1)`, releases the file, and reacquires the mmap lock if more VMAs remain. Non-file, private, or non-sync segments are just skipped.

The return value is the first hard error if present, otherwise `unmapped_error`, preserving the POSIX-facing `-ENOMEM` signal for ranges that included holes.

## Dependencies

The implementation depends on VFS file lifetime and fsync APIs from `linux/fs.h` and `linux/file.h`, memory mapping definitions from `linux/mm.h` and `linux/mman.h`, syscall definitions, current task state, and page alignment helpers. It relies on `find_vma()` from the mmap code and on filesystems implementing `vfs_fsync_range()`.

## Integration Points

`msync()` bridges user virtual memory ranges with filesystem writeback for shared mappings. It interacts with VMA lifetime through `mmap_lock`, file lifetime through `get_file()`/`fput()`, and filesystem synchronization through the VFS. It intentionally delegates asynchronous writeback policy to `fsync()` or `fadvise(FADV_DONTNEED)` rather than starting I/O for `MS_ASYNC`.

## Risks

- The mmap lock is dropped around `vfs_fsync_range()`, so the VMA scan must restart with `find_vma()` at the next address.
- File offsets must be calculated before dropping the lock and must account for `vm_pgoff`.
- Holes in the address range are not immediate fatal errors except for the `MS_ASYNC` no-op case, but they must be reported at the end.
- `MS_INVALIDATE` cannot operate on locked VMAs because invalidating mlocked pages would violate locking expectations.
- Very large ranges need overflow checks both during length rounding and `end = start + len`.

## Test/Build Signals

Build signals are ordinary MM/VFS syscall builds with `CONFIG_MMU`. Runtime signals include `msync()` rejecting bad flags and unaligned starts, returning zero for empty ranges, returning `-ENOMEM` for ranges containing holes, returning `-EBUSY` for `MS_INVALIDATE` over locked mappings, and issuing `vfs_fsync_range()` for `MS_SYNC` on shared file-backed mappings while tolerating concurrent VMA changes.

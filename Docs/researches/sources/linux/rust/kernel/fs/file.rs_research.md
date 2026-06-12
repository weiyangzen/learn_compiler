# Research: sources/linux/rust/kernel/fs/file.rs

## Purpose
This file provides Rust wrappers for open kernel files and file descriptor reservations. It models `struct file` refcounting and the kernel's subtle `fdget_pos` file-position safety rules through separate `LocalFile` and thread-safe `File` types.

## Important APIs and Data Structures
- `pub type Offset = bindings::loff_t`.
- `pub mod flags` re-exports open flags such as `O_RDONLY`, `O_RDWR`, `O_NONBLOCK`, and `O_CLOEXEC`.
- `pub struct File` is a thread-safe transparent wrapper over `struct file`.
- `pub struct LocalFile` is a non-`Send` wrapper for files that may be affected by local `fdget_pos` optimizations.
- `LocalFile::fget(fd)` obtains an `ARef<LocalFile>` via `bindings::fget`.
- `LocalFile::assume_no_fdget_pos` unsafely converts `ARef<LocalFile>` into `ARef<File>`.
- `cred`, `flags`, and `as_ptr` expose immutable file metadata.
- `FileDescriptorReservation` reserves an fd with `get_unused_fd_flags`, commits with `fd_install`, or releases on drop with `put_unused_fd`.
- `BadFdError` represents the single `EBADF` failure path for fd lookup.

## Control Flow
`fget` calls the C fd lookup, converts null to `BadFdError`, and transfers the newly acquired refcount into `ARef`. `File` dereferences to `LocalFile`, sharing safe metadata methods. Reserving an fd first calls `get_unused_fd_flags`; on success the reservation either commits by installing a file and forgetting both owned resources, or drops and returns the unused fd. `AlwaysRefCounted` implementations map `ARef` clone/drop to `get_file` and `fput`.

## Dependencies
This module uses C file APIs from `bindings`, `Credential`, `ARef`/`AlwaysRefCounted`, `Opaque`, `NotThreadSafe`, `to_result`, errno constants, and kernel formatting. It depends on kernel task identity semantics for the descriptor reservation marker.

## Integration Points
File-operation implementations, ioctl handlers, and subsystems that receive or create file descriptors use these wrappers. `LocalFile` is appropriate when the current task's fd table gives only local guarantees; `File` is required before sharing across threads or installing into an fd table.

## Risks
The core risk is unsafely asserting that no problematic `fdget_pos` call exists. Incorrect use of `assume_no_fdget_pos` may permit data races on file position. `from_raw_file` constructors rely on callers to maintain a positive refcount and correct `fdget_pos` invariants. `FileDescriptorReservation` must not move across task boundaries, hence the `NotThreadSafe` field.

## Test/Build Signals
The file contains extensive documentation but no direct tests. Build signals include successful `AlwaysRefCounted` trait implementations, binding availability for fd APIs, and type-system rejection of sending `FileDescriptorReservation` or `LocalFile` across unsupported boundaries.

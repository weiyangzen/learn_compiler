# Research: sources/linux/rust/kernel/fs/kiocb.rs

## Purpose
This file provides a minimal Rust wrapper for `struct kiocb`, the kernel I/O callback control block used by file read/write iterator paths. It exposes file private data and the current I/O position.

## Important APIs and Data Structures
- `pub struct Kiocb<'a, T>` stores a non-null `bindings::kiocb` pointer plus lifetime/type metadata.
- `unsafe fn from_raw` constructs the wrapper from a raw C pointer.
- `as_raw` returns the underlying pointer.
- `file()` borrows the file's private data as `T::Borrowed<'a>` using `ForeignOwnable`.
- `ki_pos()` reads the current file position.
- `ki_pos_mut()` returns mutable access to `ki_pos`.

## Control Flow
Creation is caller-validated through `from_raw`. `file()` follows `ki_filp` to `private_data` and delegates borrow reconstruction to `ForeignOwnable::borrow`. Position accessors directly read or mutably borrow the `ki_pos` field depending on receiver mutability.

## Dependencies
The file depends on `bindings::kiocb`, `kernel::types::ForeignOwnable`, `NonNull`, and `PhantomData`. It also relies on `struct file::private_data` having been initialized with a compatible `T`.

## Integration Points
Filesystem or driver callbacks implementing `read_iter`, `write_iter`, or similar paths can wrap raw `kiocb` pointers to access driver state and update offsets. It complements the `fs::file` abstractions but is intentionally much narrower.

## Risks
The safety contract is critical: wrong `T` for private data or an invalid/dangling `kiocb` pointer can cause type confusion. `file()` assumes shared access to private data is enough for the borrowed representation. `ki_pos_mut` requires exclusive wrapper access but cannot by itself prove higher-level kernel locking correctness.

## Test/Build Signals
No local tests are present. Build signals are successful binding to `kiocb` fields and trait resolution for `ForeignOwnable` users.

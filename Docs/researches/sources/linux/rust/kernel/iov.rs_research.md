# Research: sources/linux/rust/kernel/iov.rs

## Purpose
This file wraps kernel `struct iov_iter` as typed Rust source and destination I/O vectors. It provides safe-facing methods for copying data from iterators, copying data into iterators, advancing/reverting positions, and implementing simple reads.

## Important APIs and Data Structures
- `const ITER_SOURCE` and `ITER_DEST` mirror C iterator direction values and are asserted distinct.
- `pub struct IovIterSource<'data>` wraps a readable iterator and is intentionally not `Send`.
- `IovIterSource::from_raw`, `as_raw`, `len`, `is_empty`, `advance`, `revert`, `copy_from_iter`, `copy_from_iter_vec`, and `copy_from_iter_raw` are source APIs.
- `pub struct IovIterDest<'data>` wraps a writable iterator and is intentionally not `Send`.
- `IovIterDest::from_raw`, `as_raw`, `len`, `is_empty`, `advance`, `revert`, `copy_to_iter`, and `simple_read_from_buffer` are destination APIs.

## Control Flow
`from_raw` validates the C `data_source` direction with `assert_eq!` before reinterpreting the pointer as the Rust wrapper. Source copying into initialized buffers casts to `MaybeUninit` internally, delegates to `_copy_from_iter`, then returns the number of initialized bytes. Vector copying reserves based on the iterator's current length, copies into spare capacity, and increases vector length by the copied amount. Destination copying delegates to `_copy_to_iter`. `simple_read_from_buffer` validates nonnegative file position, handles EOF, writes from the content slice into the destination, and advances `ppos`.

## Dependencies
The file depends on `bindings::_copy_from_iter`, `_copy_to_iter`, `iov_iter_advance`, `iov_iter_revert`, `Allocator`, `Flags`, kernel `Vec`, `Opaque`, `MaybeUninit`, and low-level pointer/slice APIs.

## Integration Points
Filesystem and driver read/write iterator implementations use these wrappers with `Kiocb` and file-operation callbacks. `simple_read_from_buffer` is a direct helper for read-only virtual files or device buffers.

## Risks
`len` may overestimate actual readable/writable bytes because userspace faults can terminate copies early. `revert` is unsafe because the caller must not rewind before the beginning. Direction validation uses `assert_eq!`, so an invalid raw iterator can panic rather than return an error. The wrappers are non-`Send` through lifetime/phantom design because some iterator mappings may be thread-local.

## Test/Build Signals
No local tests exist. Build signals include direction constants passing the compile-time distinctness assertion and successful binding to iov iterator C helpers. Runtime behavior should be validated by read/write iterator users.

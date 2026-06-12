# Research: sources/gcc/libsanitizer/tsan/tsan_fd.cpp

## Purpose
Tracks file-descriptor lifetimes and models synchronization implied by I/O so TSan can treat pipes, sockets, epoll, and some file operations as happens-before edges instead of raw races.

## Important APIs/Data Structures
- `FdSync`: reference-counted synchronization object.
- `FdDesc`: per-fd metadata storing sync pointers, aux sync, creator tid/stack, and closed state.
- `FdContext`: two-level fd table plus shared sync objects and `connectsync`.
- Core APIs: `FdInit`, `FdAcquire`, `FdRelease`, `FdAccess`, `FdClose`, `FdFileCreate`, `FdDup`, `FdPipeCreate`, `FdPollAdd`, `FdSocket*`, `FdLocation`, `FdOnFork`, `File2addr`, `Dir2addr`.

## Control Flow
The table is allocated lazily in user memory so TSan can observe races on the metadata itself. Creation paths call `init(...)`, which clears old sync state, selects synchronization scope based on `flags()->io_sync`, records creator metadata, and performs either an imitated write or read on the descriptor slot. Access and release paths read the slot and translate stored sync objects into `Acquire`/`Release` edges. Close resets the slot under `SlotLocker` to avoid races with global reset logic, then drops references and records closure metadata. Special paths model pipe pairing, socket connect/accept synchronization, epoll associations, and fork-time slot resets.

## Dependencies
Depends on sanitizer atomics, TSan interceptors/runtime APIs, user-memory allocator helpers, slot locking, stack capture, and runtime flags.

## Integration Points
Used by intercepted I/O syscalls and libc wrappers to inject synchronization edges into the race detector. `FdLocation` also supports report-time decoding of fd-backed addresses.

## Risks
I/O synchronization is heuristic by design and controlled by `io_sync`; the chosen scope can trade false positives against false negatives. Missing close/open interceptors or unusual fd-sharing patterns can leave stale metadata. The fd table is capped at `1024 * 1024` descriptors, and several comments document intentionally coarse handling for tricky cases such as multiple epoll associations.

## Test/Build Signals
Built into `libtsan.la`. The file comments cite specific regression scenarios such as `fd_close_norace3.cpp`, indicating targeted tests exist for close/open, dup, pipe, socket, and epoll synchronization behavior.

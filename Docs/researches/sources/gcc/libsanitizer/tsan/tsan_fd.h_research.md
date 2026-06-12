# Research: sources/gcc/libsanitizer/tsan/tsan_fd.h

## Purpose
Declares the TSan file-descriptor synchronization interface used by intercepted I/O operations.

## Important APIs/Data Structures
- Lifecycle and query APIs: `FdInit`, `FdOnFork`, `FdLocation`.
- Access/synchronization APIs: `FdAcquire`, `FdRelease`, `FdAccess`, `FdClose`.
- Creation/modeling APIs: `FdFileCreate`, `FdDup`, `FdPipeCreate`, `FdEventCreate`, `FdSignalCreate`, `FdInotifyCreate`, `FdPollCreate`, `FdPollAdd`, `FdSocketCreate`, `FdSocketAccept`, `FdSocketConnecting`, `FdSocketConnect`.
- Path hashing helpers: `File2addr`, `Dir2addr`.

## Control Flow
This header only defines the surface. Interceptors call into these routines at I/O boundaries to create, mutate, or synchronize descriptor state.

## Dependencies
Depends on `tsan_rtl.h` for `ThreadState`, `Tid`, `StackID`, and base types.

## Integration Points
Included by TSan interceptors that instrument POSIX and dispatch-style I/O functions.

## Risks
The API is broad enough that missing a call site in an interceptor can silently weaken I/O synchronization modeling. Several operations are optional heuristics rather than exact kernel semantics.

## Test/Build Signals
Correctness is reflected indirectly by TSan I/O race tests and by successful linkage of interceptors against this API.

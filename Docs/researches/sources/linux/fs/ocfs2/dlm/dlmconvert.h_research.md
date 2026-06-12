# Research: sources/linux/fs/ocfs2/dlm/dlmconvert.h

## Purpose
`dlmconvert.h` declares the two lock-conversion entry points used outside `dlmconvert.c`: one for resources mastered locally and one for resources mastered by another node.

## Important APIs/Data Structures
- `dlmconvert_master(struct dlm_ctxt *dlm, struct dlm_lock_resource *res, struct dlm_lock *lock, int flags, int type)` converts a granted lock at the master site.
- `dlmconvert_remote(struct dlm_ctxt *dlm, struct dlm_lock_resource *res, struct dlm_lock *lock, int flags, int type)` sends a conversion request to the resource owner and tracks the local pending conversion.
- The declarations depend on opaque DLM structures and `enum dlm_status` supplied by included DLM headers in callers, especially `dlmcommon.h`/`dlmapi.h`.

## Control Flow
The header has no runtime control flow. It exists so `dlmlock.c` can dispatch convert requests without exposing `__dlmconvert_master()` or network send internals.

## Dependencies
- Must be included after definitions or declarations of `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, and `enum dlm_status`.
- Its implementation is in `dlmconvert.c`.

## Integration Points
- `dlmlock.c` includes this header and calls the exported conversion functions from the public `dlmlock()` `LKM_CONVERT` path.
- The split API mirrors the ownership decision in `dlmlock()`: local owner uses `dlmconvert_master()`, remote owner uses `dlmconvert_remote()`.

## Risks
- The header does not document locking preconditions; callers must rely on the implementation contract that these public functions take and release all needed locks.
- Prototype changes require coordinated edits in `dlmlock.c` and `dlmconvert.c`.

## Test/Build Signals
- Compile-time signal is straightforward: stale prototypes will break `dlmlock.c`.
- Behavioral testing belongs to `dlmconvert.c` through convert scenarios in the public `dlmlock()` API.

# Research: sources/gcc/libgomp/config/accel/omp-lock.h

## Purpose
This header exists for build-time ABI discovery of public OpenMP lock object sizes and alignments on accelerator targets.

## Important APIs/Data Structures
It defines `omp_lock_t`, `omp_nest_lock_t`, `omp_lock_25_t`, and `omp_nest_lock_25_t` with concrete field layouts that mirror the lock representations used by the runtime.

## Control Flow
There is no executable logic. The file's role is to expose type layout information to generator or configure-time code without dragging runtime implementation names into public headers.

## Dependencies
It depends on the synchronization model chosen for the target, especially the comment's note that futex-backed recursive locks need both counters and an owner pointer.

## Integration Points
This header is part of the build pipeline that exports ABI-compatible lock definitions for generated headers and symbol versioning.

## Risks
If these type layouts diverge from the actual runtime lock implementation, user-visible ABI breaks follow immediately. The file therefore needs to stay in lockstep with lock backend changes.

## Test/Build Signals
Signals are correct `sizeof`/alignment extraction during the build and successful interoperation between compiled user code and runtime lock entry points.

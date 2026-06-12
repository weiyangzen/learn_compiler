# Research: sources/gcc/libgomp/config/accel/lock.c

## Purpose
This file provides the accelerator-target implementation of the public OpenMP lock API by reusing the generic lock logic against the accelerator's `gomp_mutex_t` backend.

## Important APIs/Data Structures
It includes `../../lock.c` and re-exports the public lock entry points through `ialias` declarations for `omp_init_lock`, `omp_set_lock`, `omp_test_lock`, and the nested-lock variants.

## Control Flow
There is almost no local control flow: the file delegates all behavior to the generic lock implementation and only binds the exported symbol names for the accelerator target.

## Dependencies
Its real dependencies are `../../lock.c` and the target-private mutex implementation supplied by `config/accel/mutex.h`.

## Integration Points
This file is the bridge between target-private synchronization primitives and the standard OpenMP lock ABI visible to generated accelerator code.

## Risks
Because it is a thin wrapper, correctness depends on the mutex backend matching the assumptions of the generic lock code. Symbol aliasing mistakes would surface as missing or mismatched exported runtime entry points.

## Test/Build Signals
Build success requires the generic lock source to compile under accelerator constraints. Runtime signals are correct lock/nest-lock behavior through the public OpenMP API.

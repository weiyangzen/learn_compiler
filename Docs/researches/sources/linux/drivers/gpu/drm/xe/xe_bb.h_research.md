# Research: sources/linux/drivers/gpu/drm/xe/xe_bb.h

## Purpose
This header declares the public batch-buffer API used to allocate command buffers and create scheduler jobs.

## Important APIs/Data Structures
It includes `xe_bb_types.h`, forward-declares `dma_fence`, `xe_gt`, `xe_exec_queue`, `xe_sa_manager`, and `xe_sched_job`, and declares `xe_bb_new()`, `xe_bb_alloc()`, `xe_bb_init()`, `xe_bb_create_job()`, `xe_bb_create_migration_job()`, and `xe_bb_free()`.

## Control Flow
There is no executable code. The declarations expose allocation, delayed initialization, normal job creation, migration job creation, and fence-aware free operations.

## Dependencies
It depends on `xe_bb_types.h` for `struct xe_bb`.

## Integration Points
Migration code, tests, and any command-emission path that needs a small suballocated batch include this header.

## Risks
The API makes ownership important: callers must free `struct xe_bb` with `xe_bb_free()` and pass an appropriate fence when the backing suballocation is still in use.

## Test/Build Signals
Build success of `xe_bb.c` and users such as migration tests validates the declarations.

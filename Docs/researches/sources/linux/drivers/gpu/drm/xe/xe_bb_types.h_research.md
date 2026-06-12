# Research: sources/linux/drivers/gpu/drm/xe/xe_bb_types.h

## Purpose
This header defines the core batch-buffer data structure shared by the batch-buffer API and users.

## Important APIs/Data Structures
`struct xe_bb` contains `struct drm_suballoc *bo` for backing suballocated memory, `u32 *cs` as the CPU command-stream pointer, and `u32 len` as the current command length in dwords.

## Control Flow
There is no control flow. The structure is mutated by allocation, command emission, job creation, and free paths.

## Dependencies
It includes Linux integer types and forward-declares `struct drm_suballoc`.

## Integration Points
`xe_bb.c` initializes and consumes the fields; migration and other command generation code append MI commands through `cs` and update `len`.

## Risks
`len` is in dwords while allocation sizes are in bytes, so conversions must remain consistent. Callers must not write beyond the allocated command buffer or reuse the suballocation before fence completion.

## Test/Build Signals
Build coverage comes from all batch-buffer users. Runtime validation is indirect through successful command submission and migration KUnit tests.

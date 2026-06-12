# Research: sources/linux/drivers/gpu/drm/xe/xe_sa_types.h

## Purpose
Defines the Xe suballocation manager structure.

## Important APIs/Data Structures
- `struct xe_sa_manager` embeds `drm_suballoc_manager`, stores the primary backing `xe_bo`, optional shadow BO, CPU pointer, iomem flag, and shadow swap mutex.

## Control Flow
No functions are present; the fields are initialized and consumed by `xe_sa.c` and inline helpers in `xe_sa.h`.

## Dependencies
Includes DRM suballocation manager definitions and Linux mutex types. Forward-declares `xe_bo`.

## Integration Points
Shared by suballocation manager users and implementation.

## Risks
The `cpu_ptr` may point to BO vmap memory or separate staging memory depending on `is_iomem`; users must go through SA helpers rather than assuming direct coherence.

## Test/Build Signals
Compiler coverage validates layout users. Runtime behavior is covered through SA allocation/flush/sync paths.

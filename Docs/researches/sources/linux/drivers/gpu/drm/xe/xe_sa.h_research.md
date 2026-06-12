# Research: sources/linux/drivers/gpu/drm/xe/xe_sa.h

## Purpose
Declares Xe suballocated BO manager APIs and inline address/cpu pointer helpers.

## Important APIs/Data Structures
- `XE_SA_BO_MANAGER_FLAG_SHADOW` requests shadow BO support.
- `xe_sa_bo_manager_init()` wraps `__xe_sa_bo_manager_init()` with a 4 KiB guard.
- `xe_sa_bo_new()`, `xe_sa_bo_alloc()`, `xe_sa_bo_init()`, `xe_sa_bo_free()` manage suballocations.
- Inline helpers return manager GPU address, suballocation GPU address, CPU address, and swap mutex.

## Control Flow
Inline helpers translate DRM suballocation offsets into addresses using the owning `xe_sa_manager`. The implementation file handles allocation lifecycle.

## Dependencies
Includes Xe BO and SA type definitions, Linux size/type headers, and forward-declares DMA fence and tile types.

## Integration Points
Consumed by internal allocation users that need small command/state buffers with GGTT addresses.

## Risks
Callers must flush or sync when needed and must not use a suballocation after freeing it with a fence-delayed free. Shadow helpers require shadow-enabled managers.

## Test/Build Signals
Compiler coverage validates inline helpers against `struct xe_sa_manager` and DRM suballoc APIs.

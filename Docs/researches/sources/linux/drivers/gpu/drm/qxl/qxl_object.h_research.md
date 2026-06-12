# Research: sources/linux/drivers/gpu/drm/qxl/qxl_object.h

## Purpose
This header exposes QXL BO helper APIs and simple inline wrappers for reserving, unreserving, and sizing BOs.

## Important APIs/data structures
- `qxl_bo_reserve()` wraps `ttm_bo_reserve()` with driver error logging.
- `qxl_bo_unreserve()` wraps `ttm_bo_unreserve()`.
- `qxl_bo_size()` returns the embedded GEM size.
- External prototypes cover BO creation, pinning, mapping, atomic page mapping, refcounting, placement selection, and QXL BO type detection.

## Control flow
Inline control flow is limited to reservation error handling. The header defines the call contract that implementation files use before mapping or validating BOs.

## Dependencies
The header depends on `qxl_drv.h`, TTM reservation APIs, DRM device access through `bo->tbo.base.dev`, and compiler visibility of QXL BO structures.

## Integration points
Most QXL implementation files include this header for BO operations. It is the local contract for `qxl_object.c`, while higher-level files such as draw, image, ioctl, release, and display use its helpers for safe object access.

## Risks
The reservation helper always uses interruptible reservation with no deadlock context pointer, so paths requiring more complex multi-BO acquisition use `drm_exec` through release helpers instead. Callers must honor locked versus unlocked helper naming to avoid reservation assertions.

## Test/build signals
Compile success verifies all prototypes match `qxl_object.c`. Runtime reservation failures should log object pointers except for restartable signals.

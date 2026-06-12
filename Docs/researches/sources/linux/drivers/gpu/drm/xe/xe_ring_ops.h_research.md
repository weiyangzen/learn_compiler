# Research: sources/linux/drivers/gpu/drm/xe/xe_ring_ops.h

## Purpose
Declares the ring operation selector for hardware engine classes.

## Important APIs/Data Structures
- `xe_ring_ops_get(struct xe_gt *gt, enum xe_engine_class class)` returns the engine-class-specific `xe_ring_ops` table.

## Control Flow
No implementation is present; engine setup asks for ops and later scheduler code calls the returned callbacks.

## Dependencies
Includes hardware engine types and ring ops types; forward-declares `xe_gt`.

## Integration Points
Used during GT/engine initialization to attach ring emission behavior.

## Risks
Callers must handle a NULL return for unsupported engine classes.

## Test/Build Signals
Compiler coverage checks the selector signature against `xe_ring_ops.c` users.

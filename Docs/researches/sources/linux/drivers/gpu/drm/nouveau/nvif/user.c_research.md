# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/user.c

## Purpose
Constructs and destroys optional NVIF usermode objects that expose fast time and doorbell operations.

## Important APIs/data structures
Exports `nvif_user_ctor()` and `nvif_user_dtor()`. Uses a class table for Blackwell/Hopper/Ampere/Turing/Volta usermode classes, all mapped to `nvif_userc361` functions.

## Control flow
Constructor returns early if usermode is already present, selects a supported class with `nvif_mclass()`, creates the object, maps it, and records the function table. Destructor destroys the object when present and clears the function pointer.

## Dependencies
Depends on NVIF device/object helpers, class IDs, and the `nvif_userc361` implementation.

## Integration points
Device time queries and C36F channel doorbells use this optional fast path.

## Risks
`nvif_object_map()` return value is ignored, so a failed map could leave a function table installed with unusable mapped memory depending on lower-layer behavior. Unsupported hardware returns the class-selection error.

## Test/build signals
Runtime signals include usermode class selection on supported GPUs, mapped time reads, doorbell writes, and safe fallback when usermode is unavailable.

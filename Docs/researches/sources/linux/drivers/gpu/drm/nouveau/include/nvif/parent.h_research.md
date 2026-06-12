# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/parent.h

## Purpose
Defines the NVIF parent callback table used by child objects to route debug and error logging through their owning parent.

## Important APIs/Data Structures
- Structs: `nvif_object`, `nvif_parent`, `nvif_parent_func`.
- Callback members: `debugf` and `errorf`, both printf-annotated for format checking.
- Inline helpers: `nvif_parent_ctor` and `nvif_parent_dtor`.

## Control Flow
Parent owners initialize `struct nvif_parent` with `nvif_parent_ctor()`, passing logging callbacks. Child NVIF objects can then route diagnostics through the parent function table until `nvif_parent_dtor()` clears the callback pointer.

## Dependencies
- Direct includes: `nvif/os.h`.
- Depends on the forward-declared `struct nvif_object` and compiler printf-format annotations supplied by the OS include layer.

## Integration Points
- Used by NVIF object and printf helpers to reach parent-specific logging.
- Provides the parent side of the relationship consumed by `nvif/printf.h` and object wrappers that embed or reference a parent.

## Risks
The parent is only a callback pointer wrapper, so lifetime is the main risk. Logging through a parent after teardown or before constructor initialization would dereference a stale or null function table.

## Test/Build Signals
- Build signal: protected by an include guard.
- The `__printf` annotations provide compile-time format checking for parent logging callbacks.
- Runtime validation comes from object logging paths that call through the parent function table.

# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/user.h

## Purpose
Declares the NVIF user object wrapper used for user-accessible device services, including doorbell notification and device time callbacks.

## Important APIs/Data Structures
- Structs: `nvif_device`, `nvif_user`, `nvif_user_func`, and `nvif_object`.
- Callback members: `doorbell` and `time` in `struct nvif_user_func`.
- Functions/prototypes: `nvif_user_ctor` and `nvif_user_dtor`.
- Externs: `nvif_userc361` user function table.

## Control Flow
Device construction can initialize user services with `nvif_user_ctor()`, which associates an `nvif_user` object and callback table with the owning `nvif_device`. Runtime callers use the callback table for doorbell signaling and time reads, then release the object through `nvif_user_dtor()` during device teardown.

## Dependencies
- Direct includes: `nvif/object.h`.
- Depends on the common NVIF object wrapper and the forward-declared `struct nvif_device`.

## Integration Points
- Embedded in `struct nvif_device` through `nvif/device.h`.
- The callback table connects higher-level NVIF device helpers to generation-specific user-object behavior such as `nvif_userc361`.
- Doorbell and time operations integrate with channel scheduling and device timestamp users.

## Risks
The callback table is optional state tied to device lifetime. Calling `doorbell` or `time` before successful construction, after destructor cleanup, or with the wrong generation-specific function table can mis-signal channels or return invalid timestamps.

## Test/Build Signals
- Build signal: protected by an include guard.
- Build coverage must compile device code that embeds `struct nvif_user` and links the declared constructor/destructor.
- Runtime validation comes from user-object construction, doorbell signaling, time query, and device teardown paths.

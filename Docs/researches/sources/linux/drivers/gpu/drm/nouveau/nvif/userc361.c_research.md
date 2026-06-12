# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/userc361.c

## Purpose
Implements usermode object operations for C361-compatible usermode classes.

## Important APIs/data structures
Defines the exported function table `nvif_userc361` with `.time` and `.doorbell` callbacks. The callbacks operate on a mapped `struct nvif_user` object.

## Control flow
`nvif_userc361_time()` reads high/low 32-bit timer registers and repeats until the high word is stable, returning a 64-bit timestamp. `nvif_userc361_doorbell()` writes the doorbell token to register offset `0x90`.

## Dependencies
Depends on NVIF register accessors and the C361 usermode register layout.

## Integration points
Used by `nvif_user.c`, `nvif_device_time()`, and C36F channel kicks.

## Risks
Register offsets are hardware ABI. The time read loop assumes high-word stability can be reached quickly. Doorbell writes require callers to flush command memory before invoking the callback.

## Test/build signals
Runtime signs are monotonic device time and command progress after doorbell kicks. Build checks `nvif_user_func` layout.

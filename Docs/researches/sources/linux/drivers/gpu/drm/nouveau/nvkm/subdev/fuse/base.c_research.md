# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/base.c

## Purpose
`base.c` implements the common fuse subdevice wrapper and constructor.

## Important APIs/Data Structures
`nvkm_fuse_read()` dispatches to `fuse->func->read`. `nvkm_fuse_new_()` allocates `struct nvkm_fuse`, constructs the subdevice, stores the function table, and initializes a spinlock used by register-read implementations.

## Control Flow
Callers use `nvkm_fuse_read`, which immediately invokes the chip-specific read callback. Destruction returns the allocated fuse object to the NVKM object framework.

## Dependencies
It depends on `priv.h`, NVKM allocation helpers, subdevice construction, and spinlock initialization.

## Integration Points
It provides a stable fuse API while allowing generation-specific register access in separate files.

## Risks
There is no null callback guard in `nvkm_fuse_read`, so constructor correctness is required. The common lock exists, but read implementations must actually use it where needed.

## Test/Build Signals
Build signal is successful linkage of `nvkm_fuse_read` and `nvkm_fuse_new_`. Runtime signal is safe concurrent fuse reads and correct values returned by chip-specific callbacks.

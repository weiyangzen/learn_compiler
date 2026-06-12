# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/priv.h

## Purpose
`priv.h` defines the private fuse subdevice implementation contract.

## Important APIs/Data Structures
`nvkm_fuse(p)` converts from subdevice to fuse object. `struct nvkm_fuse_func` contains the chip-specific `read` callback. `nvkm_fuse_new_()` is the common constructor declaration.

## Control Flow
There is no executable flow. The callback table is installed by chip constructors and called by `nvkm_fuse_read`.

## Dependencies
It depends on `<subdev/fuse.h>` for the public fuse structure.

## Integration Points
It binds common fuse lifecycle code to NV50, GF100, and GM107 read implementations.

## Risks
A missing or wrong `read` callback breaks all fuse consumers for that GPU generation. The header does not encode locking requirements; implementations must handle register races.

## Test/Build Signals
Build signal is successful compilation of all fuse implementations against this interface. Runtime signal is correct fuse reads by consumers such as SKU/strap logic.

# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/uvfn.c

## Purpose
Implements the VFN user object mapping path that exposes the VFN register aperture to clients.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `nvkm_uvfn_map`, `nvkm_uvfn_new`.
- Static tables/objects visible in this file: `nvkm_uvfn`.
- Struct types referenced: `nvkm_uvfn`, `nvkm_object`, `nvkm_vfn`, `nvkm_device`, `nvkm_object_func`, `nvkm_oclass`.

## Control Flow
- User-object construction validates the requested object class and stores a VFN reference; map calls expose the configured VFN register aperture.
- The mapping path returns address/size data from the parent VFN function table rather than probing hardware directly.

## Dependencies
- Includes visible in this file: `priv.h`, `core/object.h`.
- Depends on Nouveau VFN, interrupt, user-object, and GSP/R535 interfaces where referenced by this file.

## Integration Points
- Integrates with Nouveau virtual-function support, user mapping, interrupt plumbing, and GSP/R535-managed construction where applicable.
- User-object classes expose a controlled register aperture to clients through the NVKM object model.

## Risks
- VFN user mapping and interrupt plumbing expose low-level device state; wrong aperture size, address, or interrupt masking can affect isolation and reliability.
- R535/GSP-managed paths depend on external firmware/RM contracts visible only through the called interfaces.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for vfn operations without timeout, fault, or warning logs.

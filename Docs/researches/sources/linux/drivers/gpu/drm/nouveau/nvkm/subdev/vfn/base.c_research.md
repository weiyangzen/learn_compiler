# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/base.c

## Purpose
Implements common VFN subdevice allocation, user object registration, interrupt binding, and construction.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_vfn_new_`.
- Static tables/objects visible in this file: `nvkm_vfn`.
- Struct types referenced: `nvkm_subdev`, `nvkm_subdev_func`, `nvkm_vfn_func`, `nvkm_device`, `nvkm_vfn`.

## Control Flow
- The constructor allocates a VFN subdevice, binds interrupt descriptors when present, and registers the user object class when a user aperture is advertised.
- Destructor and user mapping behavior are delegated through the `nvkm_vfn_func` table.

## Dependencies
- Includes visible in this file: `priv.h`.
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

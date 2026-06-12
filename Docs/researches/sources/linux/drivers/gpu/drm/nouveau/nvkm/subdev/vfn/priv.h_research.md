# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/priv.h

## Purpose
Defines the private VFN function table, interrupt table hooks, user-object metadata, and constructors.

## Important APIs and Data Structures
- Macros/constants: `__NVKM_VFN_PRIV_H__`, `nvkm_vfn`.
- Struct types referenced or declared: `nvkm_vfn`, `nvkm_vfn_func`, `nvkm_intr_func`, `nvkm_intr_data`, `nvkm_sclass`, `nvkm_device`, `nvkm_oclass`, `nvkm_object`.
- Function declarations/entry contracts are provided through the private subsystem header text.

## Control Flow
- This header is primarily a compile-time contract: included C files consume the function-table types, helper declarations, macros, and register constants it defines.
- There is no runtime branch body here; control flow is indirect through callbacks or constants declared in the header.

## Dependencies
- Includes visible in this file: `subdev/vfn.h`.
- Depends on Nouveau VFN, interrupt, user-object, and GSP/R535 interfaces where referenced by this file.

## Integration Points
- Integrates with Nouveau virtual-function support, user mapping, interrupt plumbing, and GSP/R535-managed construction where applicable.
- User-object classes expose a controlled register aperture to clients through the NVKM object model.

## Risks
- VFN user mapping and interrupt plumbing expose low-level device state; wrong aperture size, address, or interrupt masking can affect isolation and reliability.
- R535/GSP-managed paths depend on external firmware/RM contracts visible only through the called interfaces.

## Test and Build Signals
- Build signal is successful compilation of all listed source files that include or rely on this private contract.
- Interface signal is that callback-table initializers still match the declared structure fields.

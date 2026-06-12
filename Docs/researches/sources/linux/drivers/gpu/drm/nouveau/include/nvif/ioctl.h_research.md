# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/ioctl.h

## Purpose
Defines the low-level NVIF ioctl envelope, object operation opcodes, routing/owner constants, and payload structures for class query, new/delete, method, map, and unmap operations.

## Important APIs/Data Structures
- Structs: `nvif_ioctl_v0`, `nvif_ioctl_v0_hdr`, `member`, `nvif_ioctl_sclass_v0`, `nvif_ioctl_sclass_oclass_v0`, `nvif_ioctl_new_v0`, `nvif_ioctl_del`, `nvif_ioctl_mthd_v0`, `nvif_ioctl_mthd_v0_hdr`, `nvif_ioctl_map_v0`, `nvif_ioctl_unmap`.
- Functions/prototypes: `struct_group`.
- Macro/register families: `NVIF_IOCTL_V0`, `NVIF_IOCTL_MAP`.
- Defines 12 non-guard macro entries in this header.

## Control Flow
This header does not execute code; it fixes the request/response payload shapes and operation IDs used by NVIF object methods. User-facing NVIF wrappers populate these structures, the ioctl/object layer transports them, and server-side NVKM object implementations decode the same fields by version and size.

## Dependencies
- No direct includes; dependencies are supplied by the translation units that include this ABI header.

## Integration Points
- Shared across the NVIF client side and NVKM server side as the binary method/object ABI.
- ABI structures/unions: `nvif_ioctl_v0`, `nvif_ioctl_v0_hdr`, `member`, `nvif_ioctl_sclass_v0`, `nvif_ioctl_sclass_oclass_v0`, `nvif_ioctl_new_v0`, `nvif_ioctl_del`, `nvif_ioctl_mthd_v0`; operation/class constants: `NVIF_IOCTL_V0`, `NVIF_IOCTL_MAP`.

## Risks
The structures are versioned ABI payloads. Changing field order, field size, padding, constant values, or operation IDs can break compatibility between user-facing NVIF wrappers and server-side NVKM handlers.

## Test/Build Signals
- Build signal: protected by an include guard.
- contains compile-time assertions or assertion macros.
- ABI validation is primarily compile-time size/layout use plus runtime ioctl/method compatibility between NVIF and NVKM.

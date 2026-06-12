# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/ifc00d.h

## Purpose
Defines GP100 VMM object/map ABI payloads plus fault replay and fault cancel method payloads.

## Important APIs/Data Structures
- Structs: `gp100_vmm_vn`, `gp100_vmm_v0`, `gp100_vmm_map_vn`, `gp100_vmm_map_v0`, `gp100_vmm_fault_replay_vn`, `gp100_vmm_fault_cancel_v0`.
- Macro/register families: `GP100_VMM_VN`.
- Defines 2 non-guard macro entries in this header.

## Control Flow
This header does not execute code; it fixes the request/response payload shapes and operation IDs used by NVIF object methods. User-facing NVIF wrappers populate these structures, the ioctl/object layer transports them, and server-side NVKM object implementations decode the same fields by version and size.

## Dependencies
- Direct includes: `if000c.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Shared across the NVIF client side and NVKM server side as the binary method/object ABI.
- ABI structures/unions: `gp100_vmm_vn`, `gp100_vmm_v0`, `gp100_vmm_map_vn`, `gp100_vmm_map_v0`, `gp100_vmm_fault_replay_vn`, `gp100_vmm_fault_cancel_v0`; operation/class constants: `GP100_VMM_VN`.

## Risks
The structures are versioned ABI payloads. Changing field order, field size, padding, constant values, or operation IDs can break compatibility between user-facing NVIF wrappers and server-side NVKM handlers.

## Test/Build Signals
- Build signal: protected by an include guard.
- ABI validation is primarily compile-time size/layout use plus runtime ioctl/method compatibility between NVIF and NVKM.

# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/class.h

## Purpose
Collects NVIF class IDs for clients, control objects, software objects, MMU, memory, VMM, channels, display objects, engines, and chipset-specific class variants.

## Important APIs/Data Structures
- Macro/register families: `NVIF_CLASS_CLIENT`, `NVIF_CLASS_CONTROL`, `NVIF_CLASS_SW`, `NVIF_CLASS_MMU`, `NVIF_CLASS_MEM`, `NVIF_CLASS_VMM`, `NVIF_CLASS_EVENT`, `NVIF_CLASS_DISP`, `NVIF_CLASS_CONN`, `NVIF_CLASS_OUTP`, `NVIF_CLASS_HEAD`, `NVIF_CLASS_CHAN`.
- Defines 233 non-guard macro entries in this header.

## Control Flow
This header does not execute code; it fixes the request/response payload shapes and operation IDs used by NVIF object methods. User-facing NVIF wrappers populate these structures, the ioctl/object layer transports them, and server-side NVKM object implementations decode the same fields by version and size.

## Dependencies
- No direct includes; dependencies are supplied by the translation units that include this ABI header.

## Integration Points
- Shared across the NVIF client side and NVKM server side as the binary method/object ABI.
- operation/class constants: `NVIF_CLASS_CLIENT`, `NVIF_CLASS_CONTROL`, `NVIF_CLASS_SW`, `NVIF_CLASS_MMU`, `NVIF_CLASS_MEM`, `NVIF_CLASS_VMM`, `NVIF_CLASS_EVENT`, `NVIF_CLASS_DISP`, `NVIF_CLASS_CONN`, `NVIF_CLASS_OUTP` and 2 more.

## Risks
The structures are versioned ABI payloads. Changing field order, field size, padding, constant values, or operation IDs can break compatibility between user-facing NVIF wrappers and server-side NVKM handlers.

## Test/Build Signals
- Build signal: protected by an include guard.
- ABI validation is primarily compile-time size/layout use plus runtime ioctl/method compatibility between NVIF and NVKM.

# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/ioctl.h

## Purpose
Declares the server-side NVKM ioctl entry point for an NVKM client.

## Important APIs/Data Structures
- Structs: `nvkm_client`.
- Functions/prototypes: `nvkm_ioctl`.

## Control Flow
This header does not execute code; it fixes the request/response payload shapes and operation IDs used by NVIF object methods. User-facing NVIF wrappers populate these structures, the ioctl/object layer transports them, and server-side NVKM object implementations decode the same fields by version and size.

## Dependencies
- Direct includes: `core/os.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Shared across the NVIF client side and NVKM server side as the binary method/object ABI.
- ABI structures/unions: `nvkm_client`.

## Risks
The structures are versioned ABI payloads. Changing field order, field size, padding, constant values, or operation IDs can break compatibility between user-facing NVIF wrappers and server-side NVKM handlers.

## Test/Build Signals
- Build signal: protected by an include guard.
- ABI validation is primarily compile-time size/layout use plus runtime ioctl/method compatibility between NVIF and NVKM.

# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/driver.h

## Purpose
Defines the NVIF driver operations table used by the client/object layer to initialize a backend driver and issue suspend/resume, ioctl, map, and unmap operations.

## Important APIs/Data Structures
- Structs: `nvif_client`, `nvif_driver`.
- Function table callbacks: `init`, `suspend`, `resume`, `ioctl`, `map`, and `unmap` members of `struct nvif_driver`.
- Functions/prototypes: `nvif_driver_init`.
- Externs: `nvif_driver_nvkm` backend driver instance.

## Control Flow
A client calls `nvif_driver_init()` with driver/config/debug strings, a device handle, and an `nvif_client`. The selected `nvif_driver` backend then owns backend-private initialization and later services NVIF object operations through its ioctl and mapping callbacks.

## Dependencies
- Direct includes: `nvif/os.h`.
- Depends on NVIF OS types, MMIO pointer annotations, and the forward-declared `struct nvif_client`.

## Integration Points
- Bridges public NVIF client/object code to the in-kernel NVKM backend via `nvif_driver_nvkm`.
- The `ioctl` callback is the transport path for NVIF object construction, methods, class queries, and teardown.
- The `map`/`unmap` callbacks provide backend-specific mapping for object BAR or memory handles.

## Risks
The function-table contract is narrow but central. A callback signature mismatch, stale private pointer, or missing map/unmap pairing can break every NVIF object layered on the driver backend.

## Test/Build Signals
- Build signal: protected by an include guard.
- Build coverage must compile backend implementations that instantiate `struct nvif_driver` and callers that invoke `nvif_driver_init()`.
- Runtime validation comes from client creation, ioctl dispatch, suspend/resume, and MMIO mapping paths.

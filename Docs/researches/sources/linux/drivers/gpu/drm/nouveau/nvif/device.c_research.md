# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/device.c

## Purpose
Implements NVIF device object lifecycle, mapping, and time queries.

## Important APIs/data structures
Exports `nvif_device_ctor()`, `nvif_device_dtor()`, `nvif_device_map()`, and `nvif_device_time()`. Works with `struct nvif_device`, embedded root object, usermode object state, runlist cache, and `NV_DEVICE_V0_INFO/TIME` methods.

## Control flow
Constructor creates device class `0x0080`, initializes runlist/usermode state, then queries device info. Time queries use the mapped usermode time callback when available, otherwise call the device TIME method. Destructor tears down usermode, frees runlist cache, and destroys the object.

## Dependencies
Depends on NVIF client/object helpers, NVIF usermode helpers, and device interface definitions.

## Integration points
Root object for MMU, display, FIFO, usermode, and other NVIF children. Timing services feed wait loops and timestamp users.

## Risks
Fallback method-based time queries warn on failure and can return stale zeroed values. Runlist cache ownership is manual and must be freed before object destruction.

## Test/build signals
Probe-time device info query, object map success, usermode time fallback, and destructor leak checks are useful runtime signals.

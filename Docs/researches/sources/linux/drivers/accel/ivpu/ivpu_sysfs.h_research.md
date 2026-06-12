# Research: sources/linux/drivers/accel/ivpu/ivpu_sysfs.h

## Purpose
`ivpu_sysfs.h` is the minimal declaration header for IVPU sysfs registration.

## Important APIs/data structures
- Declares a single function: `ivpu_sysfs_init(struct ivpu_device *vdev)`.
- Includes `ivpu_drv.h` so callers have the concrete `struct ivpu_device` definition.

## Control flow
- No executable flow exists in the header. It exposes one setup hook that is expected to be called during device initialization.

## Dependencies
- Direct dependency on `ivpu_drv.h` rather than a forward declaration, indicating callers normally already live in driver-internal code with full device visibility.

## Integration points
- Device probe/bring-up code calls `ivpu_sysfs_init()` to publish the attribute group implemented in `ivpu_sysfs.c`.

## Risks
- The header is intentionally thin; any future expansion of sysfs lifecycle beyond init will require widening this contract.

## Test/build signals
- Build signal: successful inclusion proves the sysfs implementation remains attached to the internal device type.
- Runtime validation is simply whether `ivpu_sysfs_init()` is invoked and the expected attributes appear.

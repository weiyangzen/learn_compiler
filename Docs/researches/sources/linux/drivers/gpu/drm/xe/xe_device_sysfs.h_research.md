# Research: sources/linux/drivers/gpu/drm/xe/xe_device_sysfs.h

## Purpose
`xe_device_sysfs.h` declares the device sysfs initialization entry point for the Xe driver.

## Important APIs/data structures
The single API is `int xe_device_sysfs_init(struct xe_device *xe)`. The header forward-declares `struct xe_device` to avoid importing the full device definition into callers that only need the prototype.

## Control flow
There is no executable control flow in this header. It defines the compile-time contract used by probe/setup code to call into `xe_device_sysfs.c`.

## Dependencies
It depends only on the C compiler seeing a forward declaration of `struct xe_device`; all Linux sysfs, PCI, PM, and PCODE details remain isolated in the implementation file.

## Integration points
Device initialization code includes this header when it needs to register device-level sysfs files after `struct xe_device` has been populated enough to know D3cold, platform, and SR-IOV state.

## Risks
Because this header exposes only one coarse init call, all feature gating must remain correct in the implementation. Callers cannot request partial registration or cleanup directly; registration uses managed device cleanup.

## Test/build signals
Build coverage is a successful prototype match with `xe_device_sysfs.c`. Runtime coverage is indirect through the sysfs files registered by `xe_device_sysfs_init()`.

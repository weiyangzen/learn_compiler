# Research: sources/linux/drivers/gpu/drm/xe/xe_nvm.h

## Purpose
`xe_nvm.h` declares the Xe NVM initialization entry point.

## Important APIs/Data Structures
The header forward-declares `struct xe_device` and declares `int xe_nvm_init(struct xe_device *xe)`.

## Control Flow
Device probe calls `xe_nvm_init()` when NVM support should be set up. The implementation performs platform and SR-IOV checks before creating the auxiliary device.

## Dependencies
The header itself has no includes beyond its guard and depends only on the `xe_device` forward declaration.

## Integration Points
Probe code uses this API to publish GSC NVM resources to the auxiliary NVM driver.

## Risks
The header does not expose teardown or capability checks, so callers rely on implementation-side devm cleanup and early returns.

## Test/Build Signals
Compilation validates only the function signature. Runtime signals come from `xe_nvm.c` auxiliary device registration.

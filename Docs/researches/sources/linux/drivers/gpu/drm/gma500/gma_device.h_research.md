# Research: sources/linux/drivers/gpu/drm/gma500/gma_device.h

## Purpose
This header declares the shared GMA device helper for reading core frequency.

## Important APIs/Data Structures
It forward-declares `struct drm_device` and declares `gma_get_core_freq()`.

## Control Flow
No runtime logic is present.

## Dependencies
Only requires a DRM device forward declaration in the header; implementation dependencies live in `gma_device.c`.

## Integration Points
Included by Cedarview device setup so `cdv_chip_setup()` can call `gma_get_core_freq()`.

## Risks
The interface does not report errors, matching the implementation's best-effort behavior. Future callers cannot distinguish failed sideband access from a reported zero frequency.

## Test/Build Signals
Build signal is successful inclusion from chipset setup files. Runtime signal is nonzero `core_freq` on supported hardware after chip setup.

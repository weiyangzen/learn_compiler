# Research: sources/linux/drivers/accel/qaic/sahara.h

## Purpose
Declares the public registration interface for the QAIC Sahara MHI helper.

## Important APIs/Data Structures
Exports `sahara_register()` and `sahara_unregister()`. No protocol structures are defined here; those stay private to `sahara.c`.

## Control Flow
Header-only declarations. Runtime logic lives entirely in `sahara.c`.

## Dependencies
Depends on the corresponding implementation object being linked into the QAIC module.

## Integration Points
Included by `qaic_drv.c`, which registers Sahara during module init and unregisters it during module exit.

## Risks
Minimal; the main failure mode is declaration drift relative to the implementation.

## Test/Build Signals
Compile and link success are the main build signals. Runtime registration messages from `qaic_drv.c` confirm the API path is live.

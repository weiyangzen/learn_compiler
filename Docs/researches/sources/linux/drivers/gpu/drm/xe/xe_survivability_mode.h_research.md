# Research: sources/linux/drivers/gpu/drm/xe/xe_survivability_mode.h

## Purpose
Declares the survivability mode query and enable API.

## Important APIs/Data Structures
The public functions are boot enable, runtime enable, boot-enabled query, and requested query for `xe_device`.

## Control Flow
Probe and recovery code ask whether survivability is requested, enable boot mode when appropriate, and runtime error paths enable runtime mode when firmware recovery requires flashing.

## Dependencies
Uses Linux types and forward-declares `xe_device`.

## Integration Points
Included by device probe, firmware recovery, and any path that must alter behavior while boot survivability is active.

## Risks
Callers must respect the distinction between requested, boot-enabled, and runtime-enabled state; the header does not encode platform support constraints.

## Test/Build Signals
Compile with survivability implementation and probe users. Runtime tests should cover no-op on unsupported devices and mode-specific behavior on supported devices.

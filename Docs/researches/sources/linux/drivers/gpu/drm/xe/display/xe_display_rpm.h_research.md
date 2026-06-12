# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_rpm.h

## Purpose
This header declares the Xe runtime-PM parent-interface object for display code.

## Important APIs/data structures
- `extern const struct intel_display_rpm_interface xe_display_rpm_interface` is the exported declaration.

## Control flow
There is no executable control flow.

## Dependencies
It relies on the `struct intel_display_rpm_interface` declaration being available to includers.

## Integration points
`xe_display.c` assigns the object to `parent.rpm`, giving shared display code a runtime PM bridge.

## Risks
The header is intentionally minimal and not self-contained. Include-order mistakes can break compilation.

## Test/build signals
Successful compile and link with `xe_display_rpm.c` verify the interface declaration.

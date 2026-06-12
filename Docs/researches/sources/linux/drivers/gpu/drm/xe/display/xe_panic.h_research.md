# Research: sources/linux/drivers/gpu/drm/xe/display/xe_panic.h

## Purpose
This header declares the Xe display panic parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_panic_interface xe_display_panic_interface` is the exported declaration.

## Control flow
There is no runtime control flow.

## Dependencies
It relies on the panic interface type being visible before inclusion.

## Integration points
`xe_display.c` assigns this object to `parent.panic`, enabling DRM panic support for Xe display.

## Risks
The header is not self-contained; include order must provide the type declaration.

## Test/build signals
Successful compile and link with `xe_panic.c` verify the declaration.

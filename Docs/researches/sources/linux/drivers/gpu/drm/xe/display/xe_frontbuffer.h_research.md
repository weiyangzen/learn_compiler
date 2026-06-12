# Research: sources/linux/drivers/gpu/drm/xe/display/xe_frontbuffer.h

## Purpose
This header declares the Xe display frontbuffer parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_frontbuffer_interface xe_display_frontbuffer_interface` is the exported declaration.

## Control flow
There is no executable logic.

## Dependencies
It relies on the parent interface type being declared by the includer.

## Integration points
`xe_display.c` assigns this object to `parent.frontbuffer`.

## Risks
The header is intentionally small and not self-contained; include order must supply the interface type.

## Test/build signals
Successful compilation and linkage with `xe_frontbuffer.c` verify the interface declaration.

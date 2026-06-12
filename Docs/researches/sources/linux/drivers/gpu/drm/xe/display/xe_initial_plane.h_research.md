# Research: sources/linux/drivers/gpu/drm/xe/display/xe_initial_plane.h

## Purpose
This header declares the Xe initial-plane parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_initial_plane_interface xe_display_initial_plane_interface` is the exported declaration.

## Control flow
There is no executable logic.

## Dependencies
The parent interface type must be declared by the includer.

## Integration points
`xe_display.c` assigns the object to `parent.initial_plane`, allowing shared display probe code to use Xe's initial plane takeover functions.

## Risks
The header is not self-contained and depends on include order.

## Test/build signals
Successful compile and link with `xe_initial_plane.c` validate the declaration.

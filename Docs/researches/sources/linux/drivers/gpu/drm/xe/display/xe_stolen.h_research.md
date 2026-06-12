# Research: sources/linux/drivers/gpu/drm/xe/display/xe_stolen.h

## Purpose
This header declares the Xe display stolen-memory parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_stolen_interface xe_display_stolen_interface` is the exported declaration.

## Control flow
There is no executable logic.

## Dependencies
It expects the stolen interface type to be declared before inclusion.

## Integration points
`xe_display.c` assigns this object to `parent.stolen`.

## Risks
The header is minimal and include-order dependent.

## Test/build signals
Successful compile and link with `xe_stolen.c` validate the declaration.

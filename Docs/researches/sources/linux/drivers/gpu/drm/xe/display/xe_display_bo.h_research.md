# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_bo.h

## Purpose
This header exposes the Xe display BO parent-interface object to `xe_display.c`.

## Important APIs/data structures
- `extern const struct intel_display_bo_interface xe_display_bo_interface` is the only declaration.

## Control flow
There is no executable control flow. The object is defined in `xe_display_bo.c` and referenced during display parent-interface assembly.

## Dependencies
The header relies on `struct intel_display_bo_interface` being visible to the including translation unit; it intentionally does not include the parent-interface header itself.

## Integration points
`xe_display.c` assigns this object to `parent.bo`, allowing shared Intel display code to call Xe BO callbacks.

## Risks
The header is minimal and not self-contained. Include-order changes could fail if the parent interface type is not declared before this header is included.

## Test/build signals
Successful compilation and linkage of `xe_display.c` with `xe_display_bo.c` verify the declaration and definition match.

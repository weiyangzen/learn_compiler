# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_pcode.h

## Purpose
This header declares the Xe display pcode parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_pcode_interface xe_display_pcode_interface` is the exported declaration.

## Control flow
There is no runtime logic in this header.

## Dependencies
It depends on the parent interface type being declared before use.

## Integration points
`xe_display.c` installs this object into `parent.pcode` so shared Intel display code can access pcode mailboxes through Xe.

## Risks
Like other minimal interface headers, it is not self-contained and relies on include ordering.

## Test/build signals
Successful compilation and linkage against `xe_display_pcode.c` verify the declaration.

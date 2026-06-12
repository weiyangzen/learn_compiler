# Research: sources/linux/drivers/gpu/drm/xe/display/xe_hdcp_gsc.h

## Purpose
This header declares the Xe HDCP GSC parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_hdcp_interface xe_display_hdcp_interface` is the exported declaration.

## Control flow
There is no runtime control flow.

## Dependencies
It expects the Intel display HDCP interface type to be declared before inclusion.

## Integration points
`xe_display.c` assigns this object to `parent.hdcp`, letting shared display HDCP code use Xe's GSC transport.

## Risks
The declaration is minimal and not self-contained; include order supplies the type.

## Test/build signals
Successful compile and link with `xe_hdcp_gsc.c` verify the declaration.

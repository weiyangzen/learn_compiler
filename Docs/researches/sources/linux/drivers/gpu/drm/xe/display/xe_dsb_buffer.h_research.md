# Research: sources/linux/drivers/gpu/drm/xe/display/xe_dsb_buffer.h

## Purpose
This header declares the Xe display DSB parent-interface object.

## Important APIs/data structures
- `extern const struct intel_display_dsb_interface xe_display_dsb_interface` is the exported declaration.

## Control flow
The header has no runtime control flow.

## Dependencies
It requires the parent interface type declaration to be visible before use.

## Integration points
`xe_display.c` assigns this object to `parent.dsb`, enabling shared display DSB code to allocate and access Xe-backed buffers.

## Risks
The header is not self-contained; include ordering must provide the parent interface type.

## Test/build signals
Successful compile and link with `xe_dsb_buffer.c` verify the declaration.

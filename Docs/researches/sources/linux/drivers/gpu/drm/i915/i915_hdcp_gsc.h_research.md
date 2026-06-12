# Research: sources/linux/drivers/gpu/drm/i915/i915_hdcp_gsc.h

## Purpose
This header exposes the i915 implementation of the display HDCP GSC interface.

## Important APIs/Data Structures
- `extern const struct intel_display_hdcp_interface i915_display_hdcp_interface` is the exported callback table.
- The concrete HDCP GSC context is private to `i915_hdcp_gsc.c`.

## Control Flow
There is no header-level control flow. Display parent setup references the exported interface, and display HDCP code calls through callbacks for status, context allocation/free, and message sending.

## Dependencies
The header expects the interface type to be known by consumers and avoids additional includes.

## Integration Points
`i915_driver.c` includes this header and places the interface in `intel_display_parent_interface`. Display HDCP code uses that parent interface to avoid direct dependency on i915 GEM/GSC internals.

## Risks
Interface signature drift must be reflected in the implementation table. Minimal includes reduce coupling but require consumers to include the proper display interface definitions.

## Test/Build Signals
Compilation of the parent interface and HDCP implementation catches symbol/type mismatches. Runtime HDCP-over-GSC tests validate the callbacks.

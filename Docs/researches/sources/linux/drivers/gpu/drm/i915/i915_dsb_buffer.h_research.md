# Research: sources/linux/drivers/gpu/drm/i915/i915_dsb_buffer.h

## Purpose
This header exposes the i915 implementation of the display DSB buffer interface.

## Important APIs/Data Structures
- `extern const struct intel_display_dsb_interface i915_display_dsb_interface` is the only exported symbol.
- The concrete `struct intel_dsb_buffer` remains private to `i915_dsb_buffer.c`.

## Control Flow
There is no control flow in this header. Display parent setup references the exported interface, and the callback table handles allocation, access, flushing, GGTT offset lookup, and cleanup.

## Dependencies
The header relies on consumers already knowing or forward-declaring `struct intel_display_dsb_interface`; it deliberately avoids including a larger display header.

## Integration Points
`i915_driver.c` installs this interface into `intel_display_parent_interface`. Display DSB code calls through that parent interface rather than directly including GEM details.

## Risks
Any signature change in the display interface must be reflected by the implementation table. Keeping this header minimal reduces coupling but means include ordering must provide the interface type.

## Test/Build Signals
Compilation of `i915_driver.c` and `i915_dsb_buffer.c` catches symbol and type mismatches. Runtime validation is covered by display paths that allocate and execute DSB command buffers.

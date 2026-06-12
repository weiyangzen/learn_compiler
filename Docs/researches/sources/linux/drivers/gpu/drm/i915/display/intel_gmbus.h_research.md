# Research: sources/linux/drivers/gpu/drm/i915/display/intel_gmbus.h

## Purpose
Defines GMBUS pin IDs and declares the i915 GMBUS setup, teardown, adapter lookup, bit-bang forcing, reset, IRQ, and HDCP Aksv helper APIs.

## Important APIs/Data Structures
- Pin constants cover legacy pins, BXT/CNP+ aliases, MTP DPE, and ICP/TGP Type-C pins up to `GMBUS_NUM_PINS`.
- Declares `intel_gmbus_setup()`, `intel_gmbus_teardown()`, `intel_gmbus_is_valid_pin()`, `intel_gmbus_output_aksv()`, `intel_gmbus_get_adapter()`, `intel_gmbus_force_bit()`, `intel_gmbus_is_forced_bit()`, `intel_gmbus_reset()`, and `intel_gmbus_irq_handler()`.

## Control Flow
No runtime control flow. The pin constants provide stable identifiers that platform code passes to adapter lookup and validation.

## Dependencies
Only Linux types and forward declarations for `i2c_adapter` and `intel_display`.

## Integration Points
Included by connector/encoder code that resolves DDC adapters, display init/teardown, IRQ code, and HDCP paths.

## Risks
Pin aliases are platform-dependent; callers must validate pins with `intel_gmbus_is_valid_pin()` before assuming a constant maps to hardware. Adding new pins requires keeping `GMBUS_NUM_PINS` and platform maps in sync.

## Test/Build Signals
Compile coverage across connector code. Runtime signals include successful adapter lookup only for valid platform pins and working EDID/HDCP traffic.

# Research: sources/linux/drivers/gpu/drm/i915/intel_device_info.h

## Purpose
This header defines the i915 platform taxonomy and the static/runtime device capability structures used across the driver. It is the central contract for platform identity, subplatform bits, graphics/media IP versions, memory-region masks, page sizes, PPGTT support, and feature flags.

## Important APIs/Data Structures
- `enum intel_platform` lists Intel graphics platforms from gen2 through Meteor Lake.
- Subplatform constants define shared bit positions per parent platform.
- `enum intel_ppgtt_type` mirrors UAPI PPGTT modes.
- `DEV_INFO_FOR_EACH_FLAG()` enumerates boolean feature flags used in `struct intel_device_info`.
- `struct intel_ip_version`, `struct intel_runtime_info`, `struct intel_device_info`, and `struct intel_driver_caps` carry static and runtime capability state.
- Function declarations cover platform names, driver-create initialization, early/full runtime init, and debug printing.

## Control Flow
Static PCI match tables provide a `struct intel_device_info`; driver creation copies its embedded `__runtime` template into mutable runtime state. Early and later runtime init functions refine this state based on PCI ID, GMD registers, PCH, VT-d, and other runtime checks. Driver code then uses platform predicates and feature flags backed by these structures.

## Dependencies
- UAPI i915 PPGTT and memory class definitions.
- `intel_step`, engine masks, context types, SSEU, and GEM object cache-level constants.
- Forward declarations keep most implementation dependencies out of the header.

## Integration Points
- Almost every platform-specific i915 path relies on these flags and enums for feature selection.
- Memory-region setup consumes `memory_regions`.
- Workaround, clock-gating, GVT, and PPGTT code use platform and graphics/media IP predicates derived from these structures.
- Debug and error reporting use the print declarations.

## Risks
- Adding a platform requires coordinated updates to enum order, name arrays, masks, PCI match info, and workaround tables.
- Feature flags are compact bitfields; semantic changes can have wide driver impact.
- `__runtime` is documented as driver-create-only initial state, so accessing it after mutable runtime setup would be incorrect.
- Subplatform bit reuse is per parent platform, which can be misread if masks are compared across platforms.

## Test/Build Signals
- Implementation build checks validate platform-name array size and engine-mask capacity.
- Debug printers expose configured flags and runtime values for inspection.
- The macro-generated flag list gives compile-time consistency between storage and printing.

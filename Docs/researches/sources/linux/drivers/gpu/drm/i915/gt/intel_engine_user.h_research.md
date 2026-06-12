# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_user.h

## Purpose
`intel_engine_user.h` declares the small public interface for registering and querying engines in the user-visible i915 engine namespace.

## Important APIs/data structures
The header forward-declares `struct drm_i915_private` and `struct intel_engine_cs`. It declares `intel_engine_lookup_user()` for class/instance lookup, `intel_engines_has_context_isolation()` for reporting which UABI classes have default context isolation state, `intel_engine_add_user()` for staging discovered engines, `intel_engines_driver_register()` for final registration, and `intel_engine_class_repr()` for short class names.

## Control flow
The intended flow is staged: engine initialization calls `intel_engine_add_user()` as engines become available, and later driver registration calls `intel_engines_driver_register()` to sort, assign UABI ids, build lookup state, and compute capabilities. Consumers can then call lookup and reporting helpers.

## Dependencies
The header only includes `linux/types.h` and relies on forward declarations, keeping users decoupled from the large `intel_engine_cs` definition unless they already need it.

## Integration points
This interface connects low-level engine creation to user-facing ioctl query and scheduling capability paths. The class representation helper is also used for engine renaming and logging.

## Risks
Because the header exposes only declarations, risk is mostly contract drift: callers must respect registration phase ordering, and lookup is meaningful only after `intel_engines_driver_register()` has completed.

## Test/build signals
Build signals include compile failures for signature mismatches. Runtime validation comes from engine UABI registration checks in debug/selftest builds and from userspace engine queries observing the expected class/instance map.

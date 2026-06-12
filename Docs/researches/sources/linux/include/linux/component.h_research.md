# Research: sources/linux/include/linux/component.h

## Purpose
Declares the component framework used to bind several independently probed devices into one aggregate driver. It is common in display and media stacks where a logical device spans multiple platform devices.

## Important APIs/Data Structures
`struct component_ops` provides component `bind` and `unbind` callbacks. `struct component_master_ops` provides aggregate-driver `bind` and `unbind` callbacks. Public APIs include `component_add()`, `component_add_typed()`, `component_del()`, `component_bind_all()`, `component_unbind_all()`, `component_master_add_with_match()`, `component_master_del()`, `component_master_is_bound()`, `component_match_add_release()`, `component_match_add_typed()`, and the `component_match_add()` wrapper. Compare helpers cover OF nodes, device pointers, and device names.

## Control Flow
Component drivers register themselves with operations. The aggregate driver builds a match list, then registers master operations. Once every required component is present, the framework invokes aggregate `bind`, which usually calls `component_bind_all()` and later publishes the combined subsystem device. On failure or removal, already-bound components are unwound through unbind callbacks.

## Dependencies
The header depends on `struct device`, `linux/stddef.h`, and `linux/types.h`; implementation details live in the driver core.

## Integration Points
Used by subsystem aggregate drivers to coordinate probe ordering without hard dependencies between platform devices. Match release callbacks integrate with devm-managed cleanup for match lists.

## Risks
Aggregate lifetime does not align with individual device lifetime, and the comments explicitly warn that aggregate resources cannot be managed with devm inside aggregate bind. Partial bind failure paths must correctly unbind already-bound components. Typed matching must not collide with untyped component registrations.

## Test/Build Signals
Build drivers using both typed and untyped component registration. Runtime signals include aggregate bind only after all components exist, clean partial-bind unwind, correct unbind on component removal, and no resource leaks from aggregate bind/unbind cycles.

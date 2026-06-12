# Research: sources/linux/drivers/base/component.c

## Purpose
`component.c` implements the kernel's aggregate-device helper, used when one logical driver must coordinate several independently registered component devices. It matches components to an aggregate driver, manages aggregate bind/unbind sequencing, and uses devres to roll back partial binding safely.

## Important APIs and Data Structures
- `struct component`: a registered sub-device with `component_ops`, optional typed `subcomponent` ID, bound flag, owning `struct device`, and a pointer to the aggregate device it is currently associated with.
- `struct aggregate_device`: an aggregate driver instance with `component_master_ops`, parent device, match list, bound flag, and list membership.
- `struct component_match` and `struct component_match_array`: the dynamically sized match specification storing compare callbacks, compare data, release hooks, resolved `struct component *`, and duplicate-match markers.
- Aggregate registration APIs: `component_master_add_with_match()`, `component_master_del()`, `component_master_is_bound()`.
- Component registration APIs: `component_add()`, `component_add_typed()`, `component_del()`.
- Binding helpers for master implementations: `component_bind_all()`, `component_unbind_all()`.
- Common matching helpers: `component_compare_of()`, `component_release_of()`, `component_compare_dev()`, `component_compare_dev_name()`, `component_match_add_release()`, `component_match_add_typed()`.

## Control Flow
- Component-side registration enters `__component_add()`: allocate a `struct component`, append it to the global `component_list`, then attempt to activate any waiting aggregate drivers through `try_to_bring_up_masters()`.
- Aggregate-side registration starts in `component_master_add_with_match()`: shrink the match array to its exact size, allocate an `aggregate_device`, publish debugfs state, append it to `aggregate_devices`, and immediately attempt bind-up through `try_to_bring_up_aggregate_device()`.
- Matching is driven by `find_components()`, which walks the match array and resolves each unresolved slot via `find_component()`. A match may be by untyped compare callback or typed compare callback, and duplicate matches are recorded rather than rebound twice.
- Aggregate activation happens in `try_to_bring_up_aggregate_device()`: ensure all components are present and belong to the requesting aggregate, open a devres group on the parent, call the aggregate driver's `bind`, then either close the group and mark the aggregate bound or release it on failure.
- Master implementations usually call `component_bind_all()` from their `bind` callback. That function binds matched components in match order, with each component getting both a parent-side temporary devres group and a persistent component-side devres group. If any component bind fails, already-bound components are unbound in reverse order.
- Aggregate teardown is `take_down_aggregate_device()`, which invokes the master `unbind`, releases the aggregate's devres group, and clears the bound flag. `component_unbind_all()` is the expected helper inside that master unbind callback.
- Component removal in `component_del()` is intentionally blunt: remove the component from the global list, and if it was part of a bound aggregate, tear the whole aggregate down and detach that component from the match table before freeing it.
- The match-list builder uses devres. `component_match_add_release()` and `component_match_add_typed()` grow a managed `component_match`; on parent cleanup, `devm_component_match_release()` calls each entry's release callback and frees the compare array.

## Dependencies
- Core kernel list, mutex, and devres facilities are fundamental to the implementation.
- Device matching can integrate with OF through `device_match_of_node()` and `of_node_put()`, but the framework itself is not OF-specific.
- Optional observability depends on `CONFIG_DEBUG_FS`, which creates one debugfs file per aggregate device showing current component resolution and bound state.

## Integration Points
- DRM and other subsystem drivers use this helper when a logical device spans multiple hardware blocks that probe independently.
- The helper does not replace generic device links or PM ordering; the file explicitly positions itself as a composition mechanism rather than a runtime dependency solver.
- Master drivers must supply `component_master_ops.bind/unbind`, and component drivers must supply `component_ops.bind/unbind`; this file orchestrates those callbacks but does not implement policy beyond ordering and rollback.
- Managed match data integrates naturally with devm-style probe code because compare-data lifetime can be tied to the aggregate parent device.

## Risks
- Global lists are serialized by a single `component_mutex`. That keeps the model simple but means callback code must not violate the locking assumptions documented by helpers like `component_bind_all()` and `component_unbind_all()`.
- Duplicate matches are legal and intentionally skipped during bind/unbind, so incorrect match-list construction can silently point multiple requirements at the same component.
- Aggregate bind and component bind use separate devres groups. A regression in the open/close/release ordering would surface as leaked resources or over-release during rollback.
- Removing one bound component tears down the entire aggregate. Drivers that assume hot-removal of an individual component can be handled locally will be surprised by this behavior.

## Test and Build Signals
- Build-time variability is mainly `CONFIG_DEBUG_FS`; without it, the framework still operates but loses the `device_component` debug view.
- Runtime signals include successful aggregate binding, ordered per-component bind logs, and debugfs status files when enabled.
- Validation should exercise late component arrival, master-before-component and component-before-master registration orderings, duplicate matches, bind failure rollback, and component removal while bound.
- There are no local selftests in this file. Failures typically show up as aggregates never reaching the bound state, double-binding prevention bugs, or leaked devres state after partial binds.

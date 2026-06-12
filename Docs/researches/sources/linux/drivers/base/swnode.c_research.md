# Research: sources/linux/drivers/base/swnode.c

## Purpose

`swnode.c` implements software nodes for the firmware-node (`fwnode`) abstraction. It lets kernel code describe device properties, child hierarchies, graph endpoints, and reference relationships entirely in software so subsystems that expect firmware-backed metadata can operate without ACPI or device tree objects.

## Important APIs/Data Structures

- `struct swnode` is the runtime wrapper around a `struct software_node`. It owns a `kobject`, embedded `struct fwnode_handle`, child ID allocator, parent/child links, and flags for dynamically allocated or device-managed nodes.
- Property helpers include `property_entries_dup()`, `property_entries_free()`, and the internal readers/copy/free helpers that deep-copy integer, string, and reference properties.
- Exported identity helpers include `is_software_node()`, `to_software_node()`, and `software_node_fwnode()`.
- Registration/lifecycle APIs include `software_node_register()`, `software_node_unregister()`, `software_node_register_node_group()`, `software_node_unregister_node_group()`, `fwnode_create_software_node()`, and `fwnode_remove_software_node()`.
- Device-binding APIs include `device_add_software_node()`, `device_remove_software_node()`, `device_create_managed_software_node()`, `software_node_notify()`, and `software_node_notify_remove()`.
- `software_node_ops` is the key integration structure implementing the `fwnode_operations` table.

## Control Flow

- Property duplication starts with `property_entries_dup()`, which counts the source entries, allocates a NULL-terminated copy, then deep-copies each property through `property_entry_copy_data()`. Strings are duplicated element-by-element; inline storage is used when the payload fits.
- Registration uses `swnode_register()`: allocate a runtime `struct swnode`, obtain a per-parent or root ID through IDA, initialize the embedded `fwnode`, add a named or generated `kobject`, link into the parent’s children list, and emit a `KOBJ_ADD` uevent.
- Static nodes go through `software_node_register()`. Dynamically created property arrays go through `fwnode_create_software_node()`, which first deep-copies properties into a heap-allocated `struct software_node`.
- Unregistration is reference-count driven. `fwnode_remove_software_node()` drops the `kobject`; final cleanup runs in `software_node_release()`, which unlinks the node, frees IDs, destroys child ID allocators, and frees copied properties for dynamically allocated nodes.
- The `software_node_ops` table supplies property reads, child iteration, parent traversal, reference resolution, and graph traversal. Graph iteration recognizes `ports` and `port@N` naming conventions and parses endpoint IDs from child numbering.
- Device association is handled by `device_add_software_node()` or `device_create_managed_software_node()`, which wire the software node into `dev->fwnode` or `secondary` fwnode and optionally create sysfs links for already-registered devices.

## Dependencies

- Uses the driver core (`struct device`, `fwnode_handle`, `set_secondary_fwnode()`), kobjects/ksets/sysfs, IDA allocation, and generic property APIs.
- Depends on the naming and graph conventions used by firmware-node consumers: `ports`, `port@N`, and `remote-endpoint`.
- References `base.h` and generic firmware-node helpers outside this file.

## Integration Points

- The file is the implementation backing the property-entry tests in `sources/linux/drivers/base/test/property-entry-test.c`.
- Subsystems that already consume `fwnode` APIs can transparently use software nodes once these operations are installed.
- Device core integration is two-way: devices can gain synthetic firmware metadata, and sysfs links expose the relationship for inspection.
- Reference properties allow one software node to point at another software node or an existing firmware node, which is important for graph-based media and interconnect descriptions.

## Risks

- Lifetime management is subtle because the code mixes static descriptors, dynamically duplicated descriptors, `kobject` references, and optional device-managed cleanup.
- Graph parsing is convention-based rather than schema-validated. Misnamed child nodes silently break endpoint discovery.
- Reference properties are expected to stay out-of-line; malformed inline `DEV_PROP_REF` entries are rejected, which is correct but makes the format strict.
- Device notification paths intentionally balance extra `kobject_get()` calls with link creation/removal. Error paths here can leak references or leave stale sysfs links if changed incorrectly.

## Test/Build Signals

- The file exports a wide set of symbols consumed by driver core and tests.
- `software_node_init()` creates the top-level `software_nodes` kset at init time, which is a concrete runtime signal.
- `property-entry-test.c` directly exercises property duplication, string/integer array handling, boolean properties, and reference resolution through this implementation.
- The file’s correctness is also observable via `fwnode`-based subsystem behavior and presence of `software_node` sysfs links on bound devices.

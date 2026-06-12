# Research: sources/linux/include/linux/of.h

## Purpose
Provides the core Open Firmware / Device Tree API for representing nodes, properties, match tables, phandle arguments, changesets, iteration helpers, property readers, node reference management, and reconfiguration support.

## Important APIs/data structures
Central types include `struct device_node`, `struct property`, `struct of_phandle_args`, `struct of_device_id`, `struct of_changeset_entry`, and `struct of_changeset`. APIs cover node lookup, path/phandle parsing, compatible matching, property read helpers for scalars/arrays/strings, graph/child iteration macros, alias handling, dynamic node/property update, and node reference get/put.

## Control flow
Clients locate nodes by path, phandle, compatible string, or parent/child traversal; match tables bind devices to drivers; property helpers decode big-endian DT cells into C values; dynamic changesets attach/detach nodes or properties and notify reconfiguration users. Most APIs provide stubs when `CONFIG_OF` is disabled.

## Dependencies
Depends on core kernel lists, kobjects, device model types, fwnode abstraction, errno, spinlocks, mutexes, and big-endian cell conventions.

## Integration points
This is the root integration point for DT-backed platform discovery, bus population, interrupt/DMA/address translation, clocks, reserved memory, and driver matching.

## Risks
Reference counting of `device_node` and `property` objects is critical. DT cells are big-endian and width-dependent, so incorrect `#address-cells`, `#size-cells`, phandle argument counts, or string/property length handling can misconfigure devices.

## Test/build signals
Build signals include successful compilation with both `CONFIG_OF=y` and stubbed configurations. Runtime signals include correct driver matching, property decode results, node reference balance, and changeset notifier behavior.

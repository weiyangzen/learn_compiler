# Research: sources/linux/include/linux/extcon.h

## Purpose
Defines consumer-facing External Connector identifiers, property IDs, property values, notifier APIs, and extcon device lookup helpers.

## Important APIs/Data Structures
Constants classify connector types and IDs for USB, chargers, jacks, displays, and miscellaneous connectors. Property constants define USB VBUS/Type-C polarity/SuperSpeed and display HPD ranges. `union extcon_property_value` stores property values. APIs include `extcon_get_state()`, `extcon_get_property()`, `extcon_get_property_capability()`, connector-specific/all notifier registration, devm notifier helpers, extcon lookup by name/node/phandle, and `extcon_get_edev_name()`. `extcon_specific_cable_nb` remains deprecated.

## Control Flow
Consumers obtain an `extcon_dev`, read connector state/properties, and register notifiers for state/property changes. Disabled builds return neutral values, `NULL`, or `ERR_PTR(-ENODEV)` depending on lookup path.

## Dependencies
Includes `linux/device.h` and uses notifier, device-tree, and error-pointer conventions from included kernel context.

## Integration Points
Connects USB role/charger/display/audio consumers with provider drivers that detect external connector state.

## Risks
Connector and property numeric IDs are ABI-like within the framework. Disabled stubs may mask missing functionality. Deprecated notifier structures should not be used for new code.

## Test/Build Signals
Signals include consumer notifier tests, property capability queries, device-tree phandle lookup tests, and `CONFIG_EXTCON`/stub builds.

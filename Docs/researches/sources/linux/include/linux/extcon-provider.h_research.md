# Research: sources/linux/include/linux/extcon-provider.h

## Purpose
Declares provider-side APIs for external connector devices to register themselves, allocate state, publish connection state, and expose connector properties.

## Important APIs/Data Structures
Provider APIs include `extcon_dev_register()`, `extcon_dev_unregister()`, devm register/unregister, allocation/free helpers, `extcon_sync()`, `extcon_set_state()`, `extcon_set_state_sync()`, `extcon_set_property()`, `extcon_set_property_sync()`, and `extcon_set_property_capability()`.

## Control Flow
An extcon provider allocates an `extcon_dev` with supported cable IDs, registers it, updates state/properties when hardware changes, and syncs notifications to consumers. Disabled builds mostly return success/no-op, while allocation helpers return error pointers.

## Dependencies
Includes `linux/extcon.h`; behavior depends on `CONFIG_EXTCON`.

## Integration Points
Used by connector-detecting drivers such as USB/charger/jack/display detectors to notify extcon consumers.

## Risks
Providers must declare property capability before consumers rely on values. Disabled-config stubs can silently drop state updates. Managed and unmanaged lifetime APIs should not be mixed incorrectly.

## Test/Build Signals
Signals include provider registration tests, state/property notification to consumers, devm cleanup, and builds with and without `CONFIG_EXTCON`.

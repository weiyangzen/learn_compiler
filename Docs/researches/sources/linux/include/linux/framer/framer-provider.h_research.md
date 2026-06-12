# Research: sources/linux/include/linux/framer/framer-provider.h

## Purpose
This header declares the provider side of the generic framer framework. Framer providers create framer devices, publish device-tree translation callbacks, implement hardware operations, and notify consumers of status changes.

## Important APIs/Data Structures
- `FRAMER_FLAG_POLL_STATUS` asks the core to poll `get_status()` and notify on changes.
- `struct framer_ops` defines init/exit, power on/off, optional get/set config, optional get status, flags, and module owner.
- `struct framer_provider` tracks provider device, owner, provider list node, and `of_xlate()` callback.
- `framer_set_drvdata()` and `framer_get_drvdata()` wrap device driver data.
- Enabled builds export framer creation/destruction, devm creation, simple DT xlate, provider registration/unregistration, devm provider registration, and `framer_notify_status_change()`.
- Disabled builds return `ERR_PTR(-ENOSYS)` or no-op as appropriate.

## Control Flow
A hardware provider creates a framer with ops, registers a provider and translation function, and either calls `framer_notify_status_change()` on hardware events or enables core polling. Consumers later obtain and operate on the framer through `framer.h`.

## Dependencies
The header depends on export support, the consumer framer header, Linux types, device-tree phandle arguments, and module ownership.

## Integration Points
It is the bridge between low-level framer drivers and generic framer consumers such as telecom line-interface drivers.

## Risks
Provider ops must respect init and power reference counts managed by the core. If polling is requested, `get_status()` must be reliable and cheap enough for periodic use. Disabled generic framer support returns error pointers, so providers must handle build-time optionality.

## Test/Build Signals
Build with and without `CONFIG_GENERIC_FRAMER`. Runtime tests should create/destroy framers, register provider xlate callbacks, exercise status notification or polling, validate drvdata storage, and verify devm cleanup.

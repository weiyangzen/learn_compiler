# Research: sources/linux/include/linux/greybus/module.h

## Purpose
This header defines Greybus modules, physical Greybus units that contain one or more interfaces.

## Important APIs/Data Structures
`struct gb_module` embeds a device, points to its host device, links into the host module list, stores module id, number of interfaces, disconnected state, and a flexible array of interface pointers.

## Control Flow
SVC module insertion handling creates a module with the expected interface count, adds it to the device model, creates or attaches interfaces, and later deletes/releases it when removed or disconnected.

## Dependencies
The header depends on device model types, list heads, Greybus host devices, and interface objects.

## Integration Points
Host devices own modules through `hd_node`. Interfaces refer back to their module. Module add/delete participates in the Greybus device hierarchy exposed to drivers.

## Risks
The flexible interface array must be sized correctly at creation. Removal must account for disconnected interfaces and avoid freeing a module while interface devices still hold references.

## Test/Build Signals
Build signals include Greybus module core. Runtime signals include module insertion/removal, correct interface count handling, device reference release, and host module-list cleanup.

# Research: sources/linux/include/linux/greybus/interface.h

## Purpose
This header defines Greybus interfaces, the per-module attachment points that hold control state, manifests, bundles, identifiers, quirks, and lifecycle flags.

## Important APIs/Data Structures
`enum gb_interface_type` classifies interfaces as unknown, dummy, UniPro, or Greybus. Quirk bits describe missing CPort features, init status, GMP IDs, forced disable, legacy mode switch, missing bundle activate, and missing PM. `struct gb_interface` embeds a device, control pointer, bundle and manifest lists, IDs, features, manufacturer/product IDs, serial number, host/module pointers, mutex, lifecycle booleans, and mode-switch work/completion.

## Control Flow
Modules create interfaces with `gb_interface_create()`. Core code activates, enables, adds, disables, deactivates, deletes, and releases them as hardware appears or disappears. Mailbox events and mode-switch requests drive asynchronous state changes.

## Dependencies
The header depends on device model types, workqueues, completions, mutexes, Greybus control, host device, module, and bundle types.

## Integration Points
Manifest parsing fills bundles under an interface. Control protocol operations use `intf->control`. SVC and module code manage physical activation, mailbox events, and mode switches.

## Risks
Many booleans represent overlapping lifecycle states; inconsistent transitions can leave devices active but removed or enabled while disconnected. Quirk flags alter core behavior and must match hardware/firmware capabilities.

## Test/Build Signals
Build signals include Greybus interface core users. Runtime signals include interface activation/deactivation, manifest list population, bundle creation, mailbox event handling, and mode-switch completion.

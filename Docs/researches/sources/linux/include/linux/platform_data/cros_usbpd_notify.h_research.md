# Research: sources/linux/include/linux/platform_data/cros_usbpd_notify.h

## Purpose
This header exposes the ChromeOS EC USB-PD notifier registration API. It lets interested kernel code subscribe to USB Power Delivery events produced by the ChromeOS EC PD path.

## Important APIs/data structures
- `cros_usbpd_register_notify(struct notifier_block *nb)` registers a notifier block.
- `cros_usbpd_unregister_notify(struct notifier_block *nb)` removes a previously registered notifier block.
- The only explicit data structure dependency is Linux `struct notifier_block`.

## Control flow
Consumers allocate or embed a notifier block, register it with the USB-PD notifier provider, receive callbacks when PD state changes are broadcast, and unregister during teardown.

## Dependencies
The header includes `<linux/notifier.h>` and otherwise avoids binding consumers to ChromeOS EC protocol internals. Event payload details are intentionally hidden behind the notifier callback contract.

## Integration points
USB Type-C, power, or board-specific drivers can use this API to react to PD changes without directly polling EC USB-PD commands. The implementation is expected to be backed by the ChromeOS EC PD notifier driver named in the file comment.

## Risks
Notifier users must unregister before their storage disappears. The header does not document event values or callback payloads, so implementation/users must agree out of band. Missing notifier provider support will surface as link or probe-time failures depending on build configuration.

## Test/build signals
Build signals are successful resolution of the two exported functions and `struct notifier_block`. Runtime signals include callbacks firing on PD events and no callbacks after unregister.

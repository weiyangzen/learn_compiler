# Research: sources/linux/include/linux/reboot-mode.h

## Purpose
This header defines the registration interface for reboot-mode drivers, which translate reboot events into platform-specific magic values written to persistent hardware or firmware state.

## Important APIs/Data Structures
`struct reboot_mode_driver` stores the owning `device`, list linkage, a `write()` callback taking a magic value, and a reboot notifier block. APIs are `reboot_mode_register()`, `reboot_mode_unregister()`, `devm_reboot_mode_register()`, and `devm_reboot_mode_unregister()`.

## Control Flow
A driver fills `struct reboot_mode_driver` and registers it. During reboot notification, the implementation can call the driver's `write()` callback with the selected mode magic. Device-managed registration ties cleanup to the device lifecycle.

## Dependencies
This header references `struct device`, `struct list_head`, and `struct notifier_block` without including their defining headers in this file, relying on normal kernel include context.

## Integration Points
It integrates with the reboot notifier chain and platform drivers that preserve reboot reason/mode across reset, such as bootloader mode, recovery mode, or firmware update mode selectors.

## Risks
The `write()` callback is platform-specific and may run late in reboot flow, so it must avoid unsafe sleeping or unavailable resources according to the implementation context. Lifetime bugs are possible if unregister is missed for non-devm users.

## Test/Build Signals
Build signals include platform reboot-mode drivers compiling with the structure layout. Runtime signals include notifier registration, correct persistent magic writes, and devm cleanup when device probing fails or devices are removed.

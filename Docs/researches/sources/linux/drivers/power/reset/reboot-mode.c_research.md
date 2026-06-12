# Research: sources/linux/drivers/power/reset/reboot-mode.c

## Purpose
Provides the generic reboot-mode core library that maps reboot command strings to magic values from device-tree and calls provider-specific write callbacks during reboot.

## Important APIs/Data Structures
Important structures are local `struct mode_info` and `struct reboot_mode_sysfs_data`, plus public `struct reboot_mode_driver` from the header. Exported APIs are `reboot_mode_register`, `reboot_mode_unregister`, `devm_reboot_mode_register`, and `devm_reboot_mode_unregister`. It also defines the `reboot-mode` class and `reboot_modes` read-only sysfs attribute.

## Control Flow
Registration scans the provider device node for `mode-*` properties, stores each mode name and magic, registers a reboot notifier, and creates a class device listing modes. On reboot notification, the command string is matched directly or after replacing spaces, commas, and slashes with dashes; the provider `write` callback receives the magic. Unregister removes the notifier, destroys the class device, and frees copied mode names.

## Dependencies
Depends on OF properties, reboot notifier APIs, device class/sysfs support, devres, lists, and provider callbacks from `<linux/reboot-mode.h>`.

## Integration Points
Providers such as QCOM PON, syscon reboot mode, and NVMEM reboot mode use this file to avoid duplicating command parsing. Userspace can inspect available modes through `/sys/class/reboot-mode/<driver>/reboot_modes`.

## Risks
The code registers the reboot notifier before class-device creation succeeds; error unwind calls unregister. Empty `mode-` property names are rejected. Magic value zero is treated as no mode, so providers cannot use zero as a meaningful command magic.

## Test/Build Signals
Build with `CONFIG_REBOOT_MODE`. Tests should register providers with several `mode-*` properties, read the sysfs list, issue commands containing spaces/commas/slashes, verify write callbacks, and exercise devm unregister paths.

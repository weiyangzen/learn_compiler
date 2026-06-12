# Research: sources/linux/drivers/base/firmware_loader/fallback_table.c

## Purpose
`fallback_table.c` defines the mutable configuration state for firmware sysfs fallback and, when sysctl is enabled, publishes the corresponding `/proc/sys/kernel/firmware_config/*` knobs.

## Important APIs/Data Structures
The central data structure is `struct firmware_fallback_config fw_fallback_config`, containing `force_sysfs_fallback`, `ignore_sysfs_fallback`, `loading_timeout`, and `old_timeout`. Exported helpers are `register_firmware_config_sysctl()` and `unregister_firmware_config_sysctl()`.

## Control Flow
Static initialization seeds `force_sysfs_fallback` from `CONFIG_FW_LOADER_USER_HELPER_FALLBACK` and sets the default timeout to 60 seconds. Under `CONFIG_SYSCTL`, `register_firmware_config_sysctl()` registers a table exposing `force_sysfs_fallback` and `ignore_sysfs_fallback` as bounded unsigned-integer sysctls. Unregister reverses that and clears the saved table header.

## Dependencies
The file depends on the config structure definition from `sysfs.h`, sysctl support, and symbol export for the internal firmware-loader namespace.

## Integration Points
`fallback.c` reads and mutates this global state when deciding whether to run userspace fallback and when temporarily shortening timeouts during firmware caching. `sysfs.c` also uses the timeout field for its class attribute implementation.

## Risks
The configuration is global, not per-request or per-device, so policy changes affect all concurrent firmware loads. Because `force_sysfs_fallback` and `ignore_sysfs_fallback` can conflict conceptually, readers need to follow `fallback.c` to understand precedence.

## Test/Build Signals
The object is only built with `CONFIG_FW_LOADER_USER_HELPER`. Additional runtime signals appear only with `CONFIG_SYSCTL`, where `/proc/sys/kernel/firmware_config/force_sysfs_fallback` and `ignore_sysfs_fallback` should exist and affect fallback behavior immediately.

# Research: sources/linux/drivers/base/firmware_loader/sysfs.h

## Purpose
`sysfs.h` defines the shared interface for firmware sysfs fallback and firmware upload support. It centralizes configuration structures, helper declarations, and feature-dependent inline stubs.

## Important APIs/Data Structures
`struct firmware_fallback_config` stores global fallback policy and timeout state. `struct fw_sysfs` wraps a temporary or persistent firmware class device with pointers to `fw_priv`, `struct firmware`, and optional upload-private state. Important declarations include `register_sysfs_loader()`, `register_firmware_config_sysctl()`, `fw_create_instance()`, `fw_load_abort()`, `fw_upload_start()`, and `fw_upload_free()`.

## Control Flow
This header mostly controls compile-time flow. Under `CONFIG_FW_LOADER_USER_HELPER`, timeout getters/setters access the global fallback config. Under `CONFIG_FW_LOADER_SYSFS`, the real registration functions are available; otherwise, callers receive no-op inline stubs. Upload helpers similarly collapse to trivial stubs when `CONFIG_FW_UPLOAD` is disabled.

## Dependencies
It depends on `linux/device.h`, internal `firmware.h`, and the private firmware-loader symbol namespace. The structure layouts and declarations are tightly coupled to `sysfs.c`, `fallback.c`, `fallback_table.c`, and `sysfs_upload.c`.

## Integration Points
All sysfs-related firmware-loader sources include this header. `fallback.c` uses it for policy and request-device creation, `sysfs.c` provides the real implementations, and `sysfs_upload.c` extends the same request object model.

## Risks
Because the header uses many inline stubs, code readers can easily miss when a feature is compiled out. The single `struct fw_sysfs` type also serves both transient fallback requests and persistent upload devices, so callers must know which fields are valid for each use case.

## Test/Build Signals
Feature-dependent symbol availability is the main build signal. Runtime signs follow from enabled features: `CONFIG_FW_LOADER_USER_HELPER` exposes timeout policy, `CONFIG_FW_LOADER_SYSFS` allows firmware class registration, and `CONFIG_FW_UPLOAD` adds upload-specific attributes and worker behavior.

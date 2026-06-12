# Research: sources/linux/drivers/platform/chrome/cros_ec_sysfs.c

## Purpose

This file exposes selected ChromeOS EC controls and information through sysfs attributes on the EC class device. It provides reboot control, firmware/chip/board version reporting, flash geometry, keyboard wake angle access, USB-PD mux status, and AP-driven alt-mode reporting.

## Important APIs/Data Structures

- Sysfs handlers include `reboot_show/store`, `version_show`, `flashinfo_show`, `kb_wake_angle_show/store`, `usbpdmuxinfo_show`, and `ap_mode_entry_show`.
- `DEVICE_ATTR_*` declarations build the attribute list in `__ec_attrs`.
- `cros_ec_ctrl_visible()` hides `kb_wake_angle` unless sensorhub set `ec->has_kb_wake_angle`, and hides USB-PD attributes for non-main EC devices.
- `cros_ec_sysfs_probe()` and `cros_ec_sysfs_remove()` create/remove the attribute group on `ec_dev->class_dev.kobj`.

## Control Flow

- Probe obtains the parent `struct cros_ec_dev` and creates the shared sysfs group.
- Reboot writes parse space-separated command words and optional `at-shutdown`, then send `EC_CMD_REBOOT_EC`.
- Version reads issue `EC_CMD_GET_VERSION`, then best-effort follow-up commands for build info, chip info, and board version, appending transfer errors into the output when optional commands fail.
- Flash info reads `EC_CMD_FLASH_INFO` and formats flash/write/erase/protect sizes.
- Keyboard wake angle uses `EC_CMD_MOTION_SENSE_CMD` version 2 with `MOTIONSENSE_CMD_KB_WAKE_ANGLE`; reads use `EC_MOTION_SENSE_NO_VALUE`, writes parse a `u16`.
- USB-PD mux info queries `EC_CMD_USB_PD_PORTS`, loops over ports, reads `EC_CMD_USB_PD_MUX_INFO`, and prints decoded flags.
- AP mode entry reads `EC_FEATURE_TYPEC_REQUIRE_AP_MODE_ENTRY` from the EC feature cache.

## Dependencies

- Chrome EC command/protocol helpers, especially `cros_ec_cmd_xfer_status()` and `cros_ec_cmd()`.
- EC platform data for main-EC name filtering.
- Linux sysfs, platform driver, allocation, and string parsing helpers.
- Sensorhub and Type-C drivers indirectly influence attribute visibility and feature values.

## Integration Points

- The driver is a Chrome EC child platform driver named `cros-ec-sysfs`.
- Attributes are attached to the EC class device rather than the platform device's own kobject.
- Reboot and motion-sense commands honor `ec->cmd_offset`, so the same handlers can work with passthrough EC devices where applicable.
- USB-PD visibility is restricted to `CROS_EC_DEV_NAME` to avoid exposing PD-specific controls on secondary ECs.

## Risks

- Sysfs write parsing accepts recognized words anywhere and ignores unrecognized tokens except for the requirement that one command word be found.
- Some read handlers combine critical and best-effort EC commands; partial version output can include embedded transfer errors.
- `usbpdmuxinfo_show()` returns `-EIO` if no per-port mux info was successfully formatted.
- Reboot and hibernate commands can immediately disrupt the EC/AP relationship, so input parsing and command mapping are security-sensitive.
- Visibility depends on state set by other drivers, especially `has_kb_wake_angle`.

## Test/Build Signals

- Build signal is `module_platform_driver(cros_ec_sysfs_driver)` with ID `cros-ec-sysfs`.
- Runtime signals are the presence and contents of sysfs files `reboot`, `version`, `flashinfo`, `kb_wake_angle`, `usbpdmuxinfo`, and `ap_mode_entry` when visible.
- EC command failures surface directly as negative sysfs read/write returns or formatted error lines.

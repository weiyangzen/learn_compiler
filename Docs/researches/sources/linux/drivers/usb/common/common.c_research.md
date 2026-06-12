# Research: sources/linux/drivers/usb/common/common.c

## Purpose
This file provides USB helper functions shared by host and gadget code: enum-to-string helpers, firmware-property parsers for speed/role/OTG capabilities, endpoint interval decoding, OF companion lookup, common debugfs setup, dynamic-ID locking, and optional USB LED trigger initialization.

## Important APIs and Data Structures
Exported helpers include `usb_ep_type_string()`, `usb_otg_state_string()`, `usb_speed_string()`, `usb_get_maximum_speed()`, `usb_get_maximum_ssp_rate()`, `usb_state_string()`, `usb_get_dr_mode()`, `usb_get_role_switch_default_mode()`, `usb_decode_interval()`, `of_usb_get_dr_mode_by_phy()`, `of_usb_host_tpl_support()`, `of_usb_update_otg_caps()`, and `usb_of_get_companion_dev()`. It also exports `usb_debug_root` and `usb_dynids_lock`.

## Control Flow
Most helpers map an enum or device property to a USB core enum. The speed helpers parse `maximum-speed`, including SuperSpeedPlus generation/lane strings. Role helpers parse `dr_mode` and `role-switch-default-mode`. OTG capability setup reads OF properties into `struct usb_otg_caps`. Module initialization creates the top-level `usb` debugfs directory and initializes optional LED triggers; exit reverses those actions.

## Dependencies
The file depends on Linux device properties, OF helpers, platform-device lookup, USB ch9/OTG enums, debugfs, module infrastructure, and local `common.h` for LED trigger hooks.

## Integration Points
Host controllers, gadget controllers, role-switch code, OTG code, and debug facilities call these exported helpers to normalize firmware data and log readable USB state. `usb_debug_root` is reused by other USB common/core files as a debugfs parent.

## Risks
Firmware string parsing returns UNKNOWN for missing or unsupported values, so callers must provide sane defaults. `usb_decode_interval()` encodes speed- and endpoint-type-specific timing; mistakes propagate to user-visible topology output and scheduling assumptions. OF companion lookup walks parent/child relationships and can return NULL on non-DT systems. Common init ordering matters because other modules may expect `usb_debug_root` to exist.

## Test and Build Signals
Build coverage requires USB common support and OF/debugfs APIs where enabled. Runtime signals include correct parsing of `maximum-speed`, `dr_mode`, `hnp-disable`, `srp-disable`, `adp-disable`, visible `/sys/kernel/debug/usb`, and LED trigger registration when `USB_LED_TRIG` is configured.

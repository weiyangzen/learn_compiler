# Research: sources/linux/drivers/hid/hid-appletb-bl.c

## Purpose
This driver exposes the Apple Touch Bar backlight on selected MacBook Pro models as a Linux backlight device. It discovers the vendor-defined HID feature fields that control Touch Bar brightness, sends the initial brightness requested by a module parameter, and maps backlight core updates to HID `SET_REPORT` requests.

## Important APIs/Data Structures
- Brightness constants `APPLETB_BL_ON`, `APPLETB_BL_DIM`, and `APPLETB_BL_OFF` encode the device-specific values sent to the HID report.
- `HID_VD_APPLE_TB_BRIGHTNESS`, `HID_USAGE_AUX1`, and `HID_USAGE_BRIGHTNESS` identify the vendor-defined feature report and fields.
- Module parameter `brightness` sets the default startup brightness, clamped to the three-entry brightness map.
- `struct appletb_bl` stores the auxiliary field, brightness field, registered `backlight_device`, and whether the HID device is currently held in full-power mode.
- `appletb_bl_set_brightness()` is the central HID report writer.
- `appletb_bl_update_status()` is the backlight-core callback.

## Control Flow
`appletb_bl_probe()` parses the HID descriptor, finds the auxiliary and brightness feature fields, verifies both fields belong to the same report, allocates driver state, starts and opens HID hardware, sets the default brightness, and registers a raw backlight device named `appletb_backlight`. Backlight updates call `appletb_bl_update_status()`, which converts blanking state and logical brightness levels `0..2` into device-specific values. `appletb_bl_set_brightness()` sets the auxiliary field to `1`, writes the brightness field, powers the HID device to `PM_HINT_FULLON` before sending non-off reports, sends the feature report, and returns to normal power when brightness is off. Removal turns the Touch Bar backlight off, closes the HID device, and stops HID hardware.

## Dependencies
- Uses HID parsing, field lookup, field setting, hardware power management, and report requests.
- Uses the Linux backlight core with `BL_CORE_SUSPENDRESUME`.
- Depends on Apple Touch Bar backlight product IDs from `hid-ids.h`.
- Uses device-managed allocation and backlight registration for lifetime management.

## Integration Points
- Registered as `hid-appletb-bl` for the Apple Touch Bar backlight HID endpoint.
- Integrates with sysfs/backlight users through the `backlight_device` named `appletb_backlight`.
- Integrates with HID feature reports rather than input or output reports.
- Coordinates runtime power hints with brightness state so the device is full-on while illuminated and normal when off.

## Risks
- The driver requires a precise HID report shape: both vendor fields must exist and share the same report. Firmware changes will cause `-ENODEV`.
- The logical backlight range has only three levels, so callers expecting fine-grained brightness get coarse off/dim/on behavior.
- `hid_hw_request()` is issued without checking a completion status because it is asynchronous in this API shape; failures may only surface indirectly.
- The default brightness parameter is read-only after module load and is silently clamped above `2`.
- Probe error paths must keep HID open/start state balanced; failures after `hid_hw_open()` rely on `close_hw` and `stop_hw` labels.

## Test/Build Signals
- Build signal: the file should compile with HID and backlight support enabled.
- Runtime signal: supported 2018/2019 T2 MacBook Pro Touch Bar backlight endpoints should register `/sys/class/backlight/appletb_backlight`.
- Runtime signal: writing brightness values `0`, `1`, and `2` should send off, dim, and on HID feature reports.
- Runtime signal: blanking through the backlight core should force `APPLETB_BL_OFF`.
- Power-management signal: suspend/resume should call backlight update paths because the ops use `BL_CORE_SUSPENDRESUME`.

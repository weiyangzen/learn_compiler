# Research: sources/linux/drivers/hid/hid-accutouch.c

## Purpose
This small HID driver fixes Elo Accutouch touchscreen input mapping. Its specific job is to map all usages on the HID Button page to `BTN_TOUCH`, ensuring the touchscreen reports touch contact through the input event code expected by Linux touchscreen userspace.

## Important APIs/Data Structures
- `accutouch_input_mapping()` is the only behavioral callback. It checks `usage->hid` for `HID_UP_BUTTON` and maps matching usages to `EV_KEY`/`BTN_TOUCH`.
- `accutouch_devices[]` matches `USB_VENDOR_ID_ELO` and `USB_DEVICE_ID_ELO_ACCUTOUCH_2216`.
- `accutouch_driver` registers the HID driver with an ID table and the input-mapping hook.
- No private per-device state is allocated.

## Control Flow
The HID core matches the Accutouch USB ID and uses the generic HID probe path because this driver does not define a custom probe. During HID input mapping, `accutouch_input_mapping()` intercepts Button-page usages, calls `hid_map_usage()` to map them to `BTN_TOUCH`, and returns `1` to indicate the usage has been handled. All other usages return `0`, allowing normal HID mapping to continue.

## Dependencies
- Uses the Linux HID subsystem for matching and mapping callbacks.
- Uses the input subsystem event definitions exposed through HID headers.
- Depends on Elo vendor and product IDs from `hid-ids.h`.
- The driver is registered through `module_hid_driver()`.

## Integration Points
- Integrates with the HID input mapper by overriding only Button-page semantics.
- Relies on generic HID parsing, hardware start, input-device creation, and teardown.
- Provides the input-layer `BTN_TOUCH` signal consumed by evdev/libinput touchscreen handling.
- Module metadata exposes the driver as the Elo Accutouch HID TouchScreen driver.

## Risks
- The mapping treats every Button-page usage from the matched device as touch contact, which is appropriate for the target device but would be too broad for a more complex device.
- There is no runtime validation of report shape, so correctness depends on the matched product ID accurately identifying the known Accutouch descriptor behavior.
- The author metadata string is missing a closing angle bracket in the source, which is cosmetic but visible in module metadata.
- Because no custom probe is used, any required device initialization outside HID defaults would not happen here.

## Test/Build Signals
- Build signal: the module should compile when HID and input support are enabled and the Elo IDs exist in `hid-ids.h`.
- Runtime signal: the matched touchscreen should expose `BTN_TOUCH` in its input capabilities.
- Runtime signal: pressing the panel should generate `EV_KEY BTN_TOUCH` transitions along with the device's position reports.
- Regression signal: non-button touchscreen axes should still be mapped by the generic HID path.

# Research: sources/linux/drivers/hid/hid-letsketch.c

## Purpose

`hid-letsketch.c` is a special HID driver for LetSketch/VSON WP9620N drawing tablets. The device works generically but exposes only a partial active area and hardwired button key combinations. This driver binds only to the raw USB interface, performs the device-specific string-descriptor handshake that enables raw mode, and creates clean tablet and tablet-pad input devices.

## Important APIs and Data Structures

- `struct letsketch_data` stores the `hid_device`, the tablet and pad `input_dev` instances, and an in-range timer used to synthesize pen-out-of-range state.
- `letsketch_alloc_input_dev()` creates a managed input device and wires open/close callbacks to `hid_hw_open()` and `hid_hw_close()`.
- `letsketch_setup_input_tablet()` configures absolute X/Y/pressure axes, resolutions, and pen button capabilities.
- `letsketch_setup_input_tablet_pad()` configures five pad buttons plus minimal ABS axes/`BTN_STYLUS` metadata expected by udev/libwacom.
- `letsketch_raw_event()` decodes 12-byte raw report ID 8 packets into pen or pad input events.
- `letsketch_get_string()` wraps `usb_string()` with required delays and retries for the firmware handshake.

## Control Flow

Probe rejects non-USB devices and every interface except interface 0. It then reads a sequence of string descriptors (`0xc8` to `0xca`, `1` through `250`, `0x64`, and `0xc8`) with delays and retries. After raw mode is enabled, probe parses HID, allocates state, initializes the timer, registers the tablet input device, registers the pad input device, and starts HID with `HID_CONNECT_HIDRAW`.

During runtime, input open and close directly open or close the HID hardware. Raw event handling accepts only fixed-length report ID 8 packets. Headers with high nibble `0x80` report pen proximity, touch, stylus buttons, X/Y, and pressure, then refresh a 100 ms timer because the hardware has no explicit out-of-range report. Headers with high nibble `0xe0` map the active pad button value to `BTN_0` through `BTN_4`. Timer expiry reports `BTN_TOOL_PEN` released.

## Dependencies

The driver depends on HID, input, timer, USB interface/device APIs, `linux/unaligned.h` for little-endian 16-bit extraction, and `hid-ids.h`. It uses managed device allocation for input devices and driver data, plus `hid_hw_raw_request()` indirectly only through HID open/close and raw events.

## Integration Points

The module binds to `USB_VENDOR_ID_LETSKETCH` and `USB_DEVICE_ID_WP9620N` through `letsketch_devices[]`. It exposes two Linux input devices named `WP9620 Tablet` and `WP9620 Pad`, while leaving raw HID access connected. It intentionally ignores the other three USB interfaces because enabling interface 0 raw mode disables the default tablet/keyboard/mouse interface behavior.

## Risks

The handshake is firmware-specific and depends on many string descriptor reads; failures abort probe even though generic HID mode might have worked. The driver assumes a fixed 12-byte raw report format, fixed report ID, active area, and pressure range. The in-range timer can briefly leave pen state active after unplug or delayed packets, although managed teardown and HID close limit exposure. Unknown headers only log a warning and return, so new firmware packet types would be ignored.

## Test and Build Signals

Build coverage is selected by `CONFIG_HID_LETSKETCH`. Runtime signals include binding only to USB interface 0, log messages for the three info string descriptors, successful registration of both input devices, full active-area ABS reports, correct stylus button mapping without hardwired key combos, pad button reports as `BTN_0` through `BTN_4`, and `BTN_TOOL_PEN` release after the timer when the pen leaves range.

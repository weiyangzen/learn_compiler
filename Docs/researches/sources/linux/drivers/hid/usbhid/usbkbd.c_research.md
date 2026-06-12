# Research: sources/linux/drivers/hid/usbhid/usbkbd.c

## Purpose
`usbkbd.c` implements the simple USB HID Boot Protocol keyboard driver. It binds boot-protocol keyboard interfaces, creates an input device, reads 8-byte interrupt reports for key state changes, reports Linux input key events, and sends LED state updates through a class control request.

## Important APIs/data structures
- `usb_kbd_keycode[256]` maps HID boot keyboard scancodes to Linux input key codes.
- `struct usb_kbd` stores the input device, USB device, previous 8-byte key report, interrupt and LED URBs, LED state, device name/phys strings, coherent input/LED buffers, control request, DMA addresses, and LED spinlock/submission flag.
- URB callbacks are `usb_kbd_irq` for input reports and `usb_kbd_led` for LED control completion.
- Input callbacks are `usb_kbd_open`, `usb_kbd_close`, and `usb_kbd_event` for EV_LED changes.
- USB driver callbacks are `usb_kbd_probe` and `usb_kbd_disconnect`, registered by `module_usb_driver`.

## Control flow
- Probe accepts only HID boot keyboard interfaces with exactly one interrupt-in endpoint. It allocates `struct usb_kbd`, an input device, URBs, coherent buffers, and the LED control request.
- Probe builds a user-visible name from USB manufacturer/product or a VID/PID fallback, fills the physical path, sets input ids, enables EV_KEY/EV_LED/EV_REP, marks supported key and LED bits, fills the interrupt URB and control URB, registers the input device, and stores interface data.
- Opening the input device submits the interrupt URB. Closing kills it.
- `usb_kbd_irq` handles successful 8-byte boot reports by emitting modifier bits from byte 0, comparing old and new key arrays in bytes 2..7 for releases and presses, warning on unknown scancodes, syncing input state, copying the new report into `old`, and resubmitting the URB.
- `usb_kbd_event` handles LED changes by computing a boot LED bitmask from input LED bits, suppressing duplicate submissions, and submitting the LED URB under `leds_lock`.
- `usb_kbd_led` clears or resubmits LED control transfers until the coherent LED byte matches `newleds`.
- Disconnect clears interface data, kills the input URB, unregisters the input device, kills the LED URB, frees memory, and releases the keyboard object.

## Dependencies
- Depends on USB core, USB input helpers, HID constants, coherent DMA allocation, URBs, and the Linux input subsystem.
- Uses boot-protocol report format assumptions: 8-byte keyboard input reports and one-byte LED output report sent with class request `SET_REPORT`.
- Uses `hid_info`, `hid_warn`, and `hid_err` logging macros through USB/HID headers.

## Integration points
- Binds USB interfaces matching class HID, subclass Boot, protocol Keyboard through `USB_INTERFACE_INFO`.
- Exposes events through the Linux input layer rather than the full HID parser.
- LED state changes are initiated by input core/userspace LED updates and translated to USB control transfers.

## Risks
- The driver only supports the fixed boot-protocol report shape and ignores richer HID descriptors, NKRO reports, media keys beyond the static mapping, and multi-endpoint designs.
- Input URB resubmission from interrupt context must use `GFP_ATOMIC`; failure leaves the keyboard inactive until reopened or replugged.
- LED updates are asynchronous and protected by a spinlock; mistakes in `led_urb_submitted`, `newleds`, or coherent buffer updates can drop LED changes or double-submit the URB.
- Allocation helper returns `-1` on several failure paths, so probe reports `-ENOMEM` through its outer error value while relying on cleanup to tolerate partially allocated fields.
- Unknown scancodes produce log messages; malformed devices could generate noisy logs.

## Test/build signals
- Build coverage requires USB, HID, and input support for the `usbkbd` module.
- Runtime tests should attach a boot-protocol keyboard, open the input device, verify modifier and ordinary key press/release events, typematic repeat exposure, and LED updates for NumLock/CapsLock/ScrollLock/Compose/Kana.
- Disconnect tests should cover unplug while input URB and LED URB are active.
- Negative tests include interfaces with wrong endpoint count/type, short max packet sizes, unknown scancodes, and LED URB errors.

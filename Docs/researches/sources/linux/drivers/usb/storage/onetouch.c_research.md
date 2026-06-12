# Research: sources/linux/drivers/usb/storage/onetouch.c

## Purpose
`onetouch.c` adds input-device support for the button on Maxtor OneTouch USB hard drives while leaving storage access to the default usb-storage protocol and transport. It binds through the usb-storage unusual-device framework and registers a Linux input device for the third interrupt-in endpoint.

## Important APIs/Data Structures
- `struct usb_onetouch` stores the input device, USB device, interrupt URB, coherent data buffer, DMA address, open state, and generated name/physical path.
- `ONETOUCH_PKT_LEN` defines the two-byte interrupt packet size, and `ONETOUCH_BUTTON` maps the button to `KEY_PROG1`.
- `usb_onetouch_irq()` is the interrupt completion handler and reports button state with `input_report_key()` and `input_sync()`.
- `usb_onetouch_open()` submits the interrupt URB; `usb_onetouch_close()` kills it.
- `onetouch_connect_input()` allocates and registers the input device and stores it in `ss->extra`.

## Control Flow
- `onetouch_probe()` calls `usb_stor_probe1()` with the OneTouch unusual-device entry and then leaves the default storage protocol and transport in place before `usb_stor_probe2()`.
- The unusual-device init path calls `onetouch_connect_input()`, which validates that the current alternate setting has three endpoints and that endpoint 2 is interrupt-in.
- On successful input setup, the driver fills the interrupt URB, sets `ss->extra`, registers `onetouch_release_input()` as the destructor, and optionally installs a suspend/resume hook.
- When userspace opens the input device, the URB is submitted. Each completion reports bit `0x02` of the first data byte as the key state and resubmits the URB unless the URB was unlinked or shut down.
- On suspend/resume, `usb_onetouch_pm_hook()` kills or resubmits the URB if the input device is open.

## Dependencies
- Depends on Linux input APIs, USB interrupt URBs, coherent USB buffers, and usb-storage probe/lifetime hooks.
- Uses usb-storage `us_data` fields for the USB device/interface and extra destructor.
- Uses common usb-storage power management and reset callbacks for the storage portion.

## Integration Points
- This module is both a usb-storage subdriver and an input-device provider.
- The storage path is intentionally default; only the button is custom.
- `us->extra` is used for input state, so the init hook and destructor must not conflict with other per-device storage state.
- The input device parent is set to the USB device so sysfs topology matches the physical device.

## Risks
- The endpoint check assumes exactly three endpoints and uses endpoint index 2; descriptor variants will fail input setup even if storage still works.
- URB resubmission after generic errors can repeat indefinitely if the endpoint is persistently faulting.
- The destructor unregisters the input device and frees USB resources, so ordering with open/close and suspend hooks matters.
- Only one key bit is decoded from a small packet; any firmware variants with different button encoding are unsupported.

## Test/Build Signals
- Build signals include input subsystem symbols and successful expansion of `unusual_onetouch.h`.
- Runtime signals include input device registration, key events for `KEY_PROG1`, URB submission errors, and usb-storage probe success.
- Tests should verify storage still uses the default path, input open/close, button press/release reporting, suspend/resume with the device open, and disconnect cleanup.

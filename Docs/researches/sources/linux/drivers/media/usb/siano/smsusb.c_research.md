# Research: sources/linux/drivers/media/usb/siano/smsusb.c

## Purpose
USB transport driver for Siano SMS1xxx mobile digital TV receivers. It binds USB IDs to Siano board definitions, creates a common `smscore` device, moves messages over bulk URBs, handles first-generation firmware/mode operations, integrates optional media-controller registration, and supports suspend/resume.

## Important APIs/Data Structures
- `enum smsusb_state` tracks disconnected, suspended, and active states.
- `struct smsusb_urb_t` binds a USB URB, Siano core buffer, device pointer, list entry, and resubmission work item.
- `struct smsusb_device_t` owns the USB device, Siano core device, preallocated URB wrappers, endpoints, buffer sizing, response alignment, and state.
- Main callbacks include `smsusb_probe`, `smsusb_disconnect`, `smsusb_suspend`, `smsusb_resume`, `smsusb_sendrequest`, `smsusb_onresponse`, and `smsusb_submit_urb`.

## Control Flow
Probe validates the interface number against the board table, optionally loads first-generation firmware, selects alternate setting zero, then calls `smsusb_init_device`. Initialization discovers bulk endpoints, selects USB1 or USB2 buffer sizes, registers a media device if enabled, registers with `smscore`, allocates URBs, starts streaming, and starts the core device. Incoming bulk completions run `smsusb_onresponse`, validate and endian-fix message headers, adjust split-message alignment, pass buffers to `smscore_onresponse`, and schedule process-context resubmission. Disconnect and suspend stop streaming before unregistering or marking state.

## Dependencies
Depends on Linux USB, firmware loading, workqueues, media-device support, and common Siano headers/APIs: `smscoreapi.h`, `sms-cards.h`, and `smsendian.h`.

## Integration Points
Registers `smsusb_driver` with a large `usb_device_id` table mapping vendor/product IDs to Siano board IDs. Its send/receive handlers are transport callbacks for `smscore_register_device`. Optional media-controller paths register a media device tied to the USB interface.

## Risks
URB completion runs in interrupt context and defers resubmission via work; teardown must cancel both URBs and scheduled work to avoid use-after-free. Response alignment and split-message offset logic depends on device packet layout. Firmware-load devices re-enumerate, so probe must distinguish ROM and post-firmware IDs correctly.

## Test/Build Signals
Build should resolve common Siano symbols and produce `smsusb.ko`. Runtime signals include board-id probe logging, valid endpoint discovery, successful `smscore_start_device`, continuous URB resubmission, suspend/resume recovery, and clean disconnect without leaked buffers or scheduled work warnings.

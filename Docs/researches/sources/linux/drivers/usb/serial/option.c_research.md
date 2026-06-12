# Research: sources/linux/drivers/usb/serial/option.c

## Purpose

This file implements the `option` USB serial driver for GSM, UMTS, LTE, and related cellular modem serial functions. It exists to handle modem devices that do not work well with the generic USB serial driver, especially devices with multiple receive URBs, vendor-specific flow/modem-control behavior, interfaces that must be ignored, and modem ports where baud-rate control is not meaningful.

## Important APIs/data structures

- `option_ids[]`: a large USB device-id table covering Option, Huawei, Novatel, Dell, Quectel, Telit, Sierra, MediaTek, UNISOC, and many other modem products. Entries use `driver_info` as a bitfield of per-interface behavior flags.
- Device flag helpers: `RSVD(ifnum)` marks interfaces that should not bind, `NCTRL(ifnum)` marks interfaces without modem-control requests, `NUMEP2` requires exactly two endpoints, and `ZLP` requests zero-length packet behavior.
- `option_1port_device`: the `struct usb_serial_driver` instance. It delegates most data-plane operations to `usb_wwan_*` helpers and provides local `probe`, `attach`, `release`, and interrupt-status handling.
- `option_probe()`: validates the matched interface, rejects mass-storage and reserved network/control interfaces, enforces endpoint-count quirks, and temporarily stores `driver_info`.
- `option_attach()` and `option_release()`: allocate and free `struct usb_wwan_intf_private`, enabling `use_send_setup` unless the interface is flagged with `NCTRL`, and enabling `use_zlp` when requested.
- `option_instat_callback()`: parses interrupt status notifications and updates USB-WWAN modem signal state.

## Control flow

USB core matching selects an `option_ids[]` entry and calls `option_probe()`. Probe rejects CD-ROM emulation interfaces, reserved interface numbers, and `NUMEP2` mismatches before storing the table flags in `usb_set_serial_data()`.

On attach, the stored flags are converted into a real `usb_wwan_intf_private` object. The common USB-WWAN open, close, write, suspend, resume, port-probe, and port-remove callbacks then own normal tty data flow. Interrupt status URBs call `option_instat_callback()`, which checks for class request `0x20` notifications, extracts signal bits, updates CTS, DCD, DSR, and RI state in the per-port USB-WWAN private data, hangs up on DCD drop, and resubmits the interrupt URB unless shutdown/removal stopped it.

## Dependencies

The file depends on the Linux USB serial core, tty hangup/flip infrastructure through `usb-wwan.h`, USB device-id matching macros, URBs, bit operations, spinlocks embedded in the USB-WWAN private data, and module registration through `module_usb_serial_driver()`.

## Integration points

`option.c` is a thin policy layer over `usb_wwan.c`: it chooses which interfaces bind and how USB-WWAN should handle modem setup and ZLP behavior. It also deliberately avoids interfaces expected to be handled by other subsystems, such as mass-storage CD-ROM emulation and network/QMI/NDIS-style interfaces. The match table is a major integration point with user-visible modem support because small `driver_info` changes decide whether a given composite interface appears as a tty or remains available to another driver.

## Risks

The table is large and heavily quirk-driven, so incorrect interface flags can either bind a network/control interface as a tty or hide a valid AT/diagnostic port. `NCTRL()` and `RSVD()` are only defined for interface numbers through `FLAG_IFNUM_MAX`; devices with higher interface numbers need different matching logic. The interrupt callback assumes the notification payload layout used by supported devices, so malformed or short vendor notifications can only be diagnosed through debug logs. DCD-drop hangup behavior is user visible and depends on correct modem signal decoding.

## Test/build signals

Build coverage requires the USB serial and USB-WWAN helpers to compile and link with this driver. Runtime signals include the `option` module binding only expected modem interfaces, `/dev/ttyUSB*` nodes appearing for AT/NMEA/diagnostic ports, no binding to mass-storage or network interfaces, working DTR/RTS setup through USB-WWAN where enabled, and debug logs from `option_instat_callback()` showing modem signal updates on devices with interrupt notifications.

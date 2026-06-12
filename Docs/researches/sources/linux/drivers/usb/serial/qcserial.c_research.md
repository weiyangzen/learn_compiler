# Research: sources/linux/drivers/usb/serial/qcserial.c

## Purpose

This file implements the Qualcomm USB serial driver for Gobi/QDL, Sierra Wireless, Huawei, and related mobile-broadband modem layouts. It decides which vendor-specific composite interfaces should become tty ports and which network/QMI interfaces should be left for other drivers, then delegates normal serial I/O to the shared USB-WWAN helper layer.

## Important APIs/data structures

- `enum qcserial_layouts`: layout tags for Gobi 2000/default, Gobi 1000, Sierra Wireless, and Huawei devices.
- Match helper macros `DEVICE_G1K()`, `DEVICE_SWI()`, and `DEVICE_HWI()`: populate `id_table[]` entries with `driver_info` layout tags.
- `id_table[]`: supports Gobi 1000/2000/3000, generic Qualcomm QDL/modem IDs, Sierra Wireless modules, Dell/HP branded modules, Huawei layouts, and a Quectel EC20 special case.
- `handle_quectel_ec20()`: maps EC20 interface numbers to DM/DIAG, NMEA, modem, or ignored NDIS behavior.
- `qcprobe()`: validates vendor-specific interfaces, handles QDL alternate settings, applies layout-specific interface filtering, selects altsettings, and records whether USB-WWAN modem-control setup should be enabled.
- `qc_attach()` and `qc_release()`: allocate and free `struct usb_wwan_intf_private`.
- `qcdevice`: the USB serial driver descriptor that uses USB-WWAN callbacks for open, close, DTR/RTS, write, modem-control, suspend/resume, and per-port state.

## Control flow

After a USB ID match, `qcprobe()` rejects non-vendor-specific interfaces. In single-interface QDL mode, it selects altsetting 1 when older devices expose a QDL altsetting with bulk-in and bulk-out endpoints, or accepts the single-altsetting case. In composite mode it starts from altsetting 0 and filters interfaces according to the layout tag.

For Gobi 1000, only DM/DIAG and modem interfaces are accepted, with DM/DIAG using altsetting 1. For Gobi 2000 and newer, the QMI/net interface is rejected while DM/DIAG, modem, and NMEA are accepted; the EC20 five-interface layout is handled separately. Sierra Wireless layouts accept DM/DIAG, NMEA, and modem ports, enabling send-setup for NMEA and modem. Huawei layouts classify by interface protocol and reject known QMI and NCM-like protocols while treating other vendor-specific functions as serial. If a valid altsetting is selected, probe calls `usb_set_interface()` and stores the send-setup decision.

Attach converts the stored boolean into a USB-WWAN private object. The registered driver then uses USB-WWAN data-plane and modem-control callbacks for the lifetime of the tty port, with optional suspend/resume integration under `CONFIG_PM`.

## Dependencies

The file depends on USB descriptor inspection, alternate-setting selection through `usb_set_interface()`, the USB serial core, tty infrastructure through USB-WWAN, spinlocks embedded in `usb_wwan_intf_private`, and module registration via `module_usb_serial_driver()`.

## Integration points

`qcserial` integrates with `usb_wwan.c` for actual tty I/O and modem-control setup. It also coordinates with other USB modem/network drivers by refusing QMI, NDIS, and NCM-like interfaces that should be owned by drivers such as QMI/WWAN or Huawei CDC-NCM handlers. The layout-specific filtering is the main contract that prevents composite cellular devices from exposing the wrong functions as ttyUSB ports.

## Risks

Interface-number assumptions are layout-specific and can break on firmware variants. A bad `driver_info` layout tag can claim network interfaces or hide diagnostic/modem ports. Single-interface QDL detection assumes endpoint order and altsetting counts, so unusual descriptors are rejected. Huawei filtering treats unknown vendor-specific protocols as serial unless they are in the explicit non-serial list, which can overbind future network/control functions. Failure from `usb_set_interface()` converts to `-ENODEV`, preventing bind even if the ID matched.

## Test/build signals

Build signals include successful linkage with `usb-wwan` helpers and optional PM callbacks. Runtime signals include correct ttyUSB exposure for DM/DIAG, NMEA, and modem ports, no binding to QMI/NDIS/NCM network functions, successful QDL altsetting selection for firmware-download mode, `use_send_setup` on Sierra modem/NMEA ports, and clean suspend/resume behavior when `CONFIG_PM` is enabled.

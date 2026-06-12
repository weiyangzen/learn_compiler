# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8723du.c

## Purpose

`rtw8723du.c` is the USB bus glue module for Realtek RTL8723DU devices and at least one Edimax-branded USB adapter. It maps USB IDs to `rtw8723d_hw_spec` and delegates USB probe/disconnect behavior to common `rtw88` USB support.

## Important APIs/Data Structures

- `rtw_8723du_id_table[]` matches Realtek vendor/product `0x0bda:0xd723` with vendor-specific interface class values and Edimax `0x7392:0xd611`, both pointing `.driver_info` at `rtw8723d_hw_spec`.
- `rtw8723du_probe()` is a thin wrapper around `rtw_usb_probe()`.
- `rtw_8723du_driver` is a `struct usb_driver` using the ID table, wrapper probe, and `rtw_usb_disconnect`.
- `MODULE_DEVICE_TABLE(usb, ...)` enables USB modalias autoload.
- `module_usb_driver()` supplies module registration boilerplate.

## Control Flow

When a matching USB interface appears, the USB core calls `rtw8723du_probe()`, which immediately calls `rtw_usb_probe()`. The common USB layer uses `.driver_info` to retrieve `rtw8723d_hw_spec` and then performs shared transport and chip initialization. Disconnect goes directly to `rtw_usb_disconnect()`.

## Dependencies

The file depends on Linux USB/module headers, common `rtw88` definitions in `main.h`, the RTL8723D chip descriptor in `rtw8723d.h`, and USB transport helpers in `usb.h`.

## Integration Points

This module binds USB RTL8723DU hardware to the shared 8723D chip implementation. Device-specific behavior after probe is controlled by `rtw8723d.c` and common USB transport code, not by this wrapper.

## Risks

- USB ID/interface matching must be precise; too narrow misses devices and too broad can bind unsupported interfaces.
- The wrapper adds no validation beyond common USB probe, so wrong `driver_info` would result in incorrect firmware/tables/calibration.
- No explicit PM callbacks are declared here; power behavior depends on common USB driver support.

## Test/Build Signals

Build signals include USB modalias generation and successful linkage to `rtw_usb_probe()`/`rtw_usb_disconnect()`. Runtime signals include autoload for Realtek and Edimax IDs, successful firmware load, interface creation, traffic over USB, and clean disconnect handling.

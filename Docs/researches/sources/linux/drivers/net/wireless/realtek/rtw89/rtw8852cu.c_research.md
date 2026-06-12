# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852cu.c

## Purpose
This file registers the USB variant of the Realtek RTL8852C wireless device as the `rtw8852cu` driver. It supplies USB register offsets, RX aggregation alignment, endpoint-to-DMA queue mapping, and USB device IDs that all share the common `rtw8852c_chip_info` implementation.

## Important APIs/Data Structures
- `rtw8852c_usb_info`: USB HCI description including V1 register addresses, RX aggregation alignment of 8 bytes, and `bulkout_id` mappings for access categories, management/high queues, and H2C.
- `rtw89_8852cu_info`: driver-info object linking `rtw8852c_chip_info` to the USB bus info.
- `rtw_8852cu_id_table`: USB vendor/product/interface match table for multiple branded 8852CU adapters.
- `rtw_8852cu_driver`: Linux USB driver object using common `rtw89_usb_probe` and `rtw89_usb_disconnect`.

## Control Flow
`module_usb_driver()` registers the USB driver at module load. USB core matches devices using `USB_DEVICE_AND_INTERFACE_INFO(..., 0xff, 0xff, 0xff)`. For a match, `.driver_info` points to `rtw89_8852cu_info`, and the common USB probe path consumes the USB register map and endpoint assignments. Disconnect is entirely delegated to `rtw89_usb_disconnect`.

## Dependencies
The file depends on Linux USB/module headers, `rtw8852c.h` for shared chip data, `reg.h` for HCI register addresses, and `usb.h` for the rtw89 USB HCI abstractions and probe/disconnect entry points.

## Integration Points
This file is the USB bus binding layer for 8852C. It integrates USB device discovery with the generic rtw89 USB transport and the shared RTL8852C chip implementation. The endpoint table ties rtw89 DMA queue identifiers to USB bulk-out endpoints, which is critical for traffic scheduling.

## Risks
Endpoint mapping errors can route traffic to the wrong pipe or starve management/H2C queues. The broad vendor-specific interface class match requires the product IDs to be accurate so unrelated vendor-specific devices are not matched. RX aggregation alignment must match firmware and USB transport expectations.

## Test/Build Signals
Build signals include successful module compilation and USB modalias generation for all listed VID/PID pairs. Runtime signals include successful `rtw89_usb_probe`, correct firmware/H2C command delivery through endpoint 2, stable data traffic on mapped bulk-out queues, and clean disconnect without URB leaks.

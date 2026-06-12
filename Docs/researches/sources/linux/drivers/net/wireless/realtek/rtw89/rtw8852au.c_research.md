# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852au.c

## Purpose

`rtw8852au.c` is the USB bus binding module for RTL8852AU-class devices. It supplies USB register and endpoint configuration, maps USB vendor/product IDs to `rtw8852a_chip_info`, and registers a Linux `usb_driver` that delegates probing and disconnect handling to common rtw89 USB code.

## Important APIs and Data Structures

`rtw8852a_usb_info` is a `struct rtw89_usb_info` with USB register addresses, RX aggregation alignment, and a `bulkout_id` map from rtw89 DMA queues to USB bulk-out endpoints. Data queues use endpoints 3, 5, 4, and 6, management/high queues use endpoints 0 and 1, and H2C uses endpoint 2.

`rtw89_8852au_info` is a `struct rtw89_driver_info` that binds `rtw8852a_chip_info` to the USB info table.

`rtw_8852au_id_table` contains USB device/interface matches for multiple vendors and product IDs, all using vendor-specific interface class/subclass/protocol `0xff/0xff/0xff` and the same `rtw89_8852au_info`.

`rtw_8852au_driver` is the Linux `usb_driver` with `.probe = rtw89_usb_probe` and `.disconnect = rtw89_usb_disconnect`.

## Control Flow

`module_usb_driver(rtw_8852au_driver)` registers the USB module. On matching a USB interface, USB core calls `rtw89_usb_probe`; the common probe code receives `driver_info`, then initializes the rtw89 device using RTL8852A chip data and the USB endpoint/register map. Disconnect is entirely delegated to `rtw89_usb_disconnect`.

## Dependencies

The file includes Linux module and USB headers, plus local `rtw8852a.h`, `reg.h`, and `usb.h`. It depends on `rtw8852a_chip_info`, USB HCI structures, DMA queue IDs, and common USB probe/disconnect implementation.

## Integration Points

The main integration is between USB ID matching and common rtw89 USB HCI setup. The `bulkout_id` table is the operational bridge between logical rtw89 DMA queues and USB transport endpoints.

The file also integrates with kernel module autoloading through `MODULE_DEVICE_TABLE(usb, ...)` and with Kbuild naming through `.name = KBUILD_MODNAME`.

## Risks

Endpoint mapping is hardware-contract sensitive. A wrong queue-to-endpoint map can cause TX starvation, H2C command failure, or traffic being routed to the wrong USB pipe.

The broad vendor-specific interface match requires careful product ID maintenance. If an ID is added for an incompatible device variant, the common probe may try to initialize unsupported hardware with RTL8852A assumptions.

## Test and Build Signals

Build signals are successful compilation with USB support and resolution of `rtw8852a_chip_info` and `rtw89_usb_*` symbols. Runtime signals include module autoload for listed VID/PID pairs, successful USB probe, endpoint discovery matching the static `bulkout_id` map, firmware/H2C command transport over endpoint 2, normal TX/RX traffic, and clean disconnect teardown.

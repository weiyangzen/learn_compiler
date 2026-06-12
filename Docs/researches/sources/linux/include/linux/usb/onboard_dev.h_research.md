# Research: sources/linux/include/linux/usb/onboard_dev.h

## Purpose
Declares helpers for creating and destroying platform devices associated with onboard USB devices.

## Important APIs/Data Structures
`onboard_dev_create_pdevs(struct usb_device *parent_dev, struct list_head *pdev_list)` creates associated platform devices. `onboard_dev_destroy_pdevs(struct list_head *pdev_list)` tears them down. Stubs compile away when `CONFIG_USB_ONBOARD_DEV` is disabled.

## Control Flow
USB core or hub code discovers an onboard USB device and asks this helper to create platform devices tied to that USB parent. During disconnect or cleanup it destroys the platform devices recorded in the list.

## Dependencies
Depends on `CONFIG_USB_ONBOARD_DEV`, `struct usb_device`, `struct list_head`, and platform-device implementation in the corresponding driver code.

## Integration Points
Connects USB enumeration with board-described companion devices such as onboard hubs requiring regulators, clocks, resets, or power sequencing.

## Risks
Lifetime ordering between USB parent and created platform devices is critical. Disabled stubs mean callers must tolerate no companion platform devices. The list must be initialized and owned by the caller.

## Test/Build Signals
Signals include builds with and without `CONFIG_USB_ONBOARD_DEV`, onboard hub probe, companion platform device creation, disconnect teardown, and repeated re-enumeration without leaked devices.

# Research: sources/linux/drivers/usb/misc/onboard_usb_dev.c

## Purpose
This file implements power and association management for discrete onboard USB devices such as hubs, cameras, WiFi adapters, and voice processors. It combines a platform driver that controls regulators, reset GPIOs, clocks, and optional I2C initialization with a USB device driver that links enumerated USB devices back to their platform power controller.

## Important APIs/data structures
`struct onboard_dev` stores regulator bulk data, device pointer, matched pdata, optional reset GPIO and clock, suspend policy flags, power state, teardown flag, associated USB-device list, and a mutex. `struct usbdev_node` links enumerated USB devices to the platform object.

Important functions include `onboard_dev_probe()`, `onboard_dev_remove()`, `onboard_dev_power_on()`, `onboard_dev_power_off()`, suspend/resume callbacks, `onboard_dev_add_usbdev()`, `onboard_dev_remove_usbdev()`, `_find_onboard_dev()`, `onboard_dev_usbdev_probe()`, and `onboard_dev_usbdev_disconnect()`. Optional USB5744 helpers perform SMBus register initialization.

## Control flow
Module init registers the USB device driver first, then the platform driver. Platform probe obtains match data from `onboard_usb_dev.h`, gets regulators, optional clock, and optional reset GPIO, initializes state, powers the device on, performs optional USB5744 I2C initialization, and schedules deferred `driver_attach()` for the USB device driver.

When a matching USB device enumerates and has an OF node, the USB-device probe finds the associated platform device by node or peer-hub node, stores the platform object as USB device drvdata, adds the USB device to the platform list, and creates a sysfs link from the platform device to the USB device. Suspend powers off the platform device unless it is configured to stay powered or wakeup-enabled descendants require power. Remove unbinds associated USB devices while carefully dropping the mutex around `device_release_driver()`, then powers off.

## Dependencies
The file depends on platform and USB device drivers, OF matching, regulators, GPIO consumers, optional clocks, optional I2C support, USB hub/HCD helpers, suspend hooks, sysfs links, workqueues, and the pdata/match table in `onboard_usb_dev.h`.

## Integration points
Platform binding uses `onboard_dev_match` compatible strings. USB binding uses a USB device ID table plus `generic_subclass` matching and requires a device-tree node on the USB device. `onboard_usb_dev_pdevs.c` can create the platform devices for USB hub child nodes. The `always_powered_in_suspend` sysfs attribute is visible only for hub pdata.

## Risks
There are two driver models sharing one physical device, so probe order and teardown are race-sensitive. `_find_onboard_dev()` defers when platform drvdata is not ready. Nested onboard hubs require deferred driver attachment to avoid self-deadlocks. Peer hubs must map to one platform device. Powering off during suspend must respect wakeup-capable descendants. Optional USB5744 I2C initialization forces always-on suspend behavior after SMBus setup.

## Test/build signals
Build signals include OF and USB device tables, platform and USB driver registration, PM ops, and optional `CONFIG_USB_ONBOARD_DEV_USB5744` code. Runtime signals include regulators and reset GPIO sequencing, sysfs USB-device links, USB device association by OF node, correct peer-hub behavior, suspend power policy, clean unbind/removal, and successful USB5744 SMBus attach when configured.

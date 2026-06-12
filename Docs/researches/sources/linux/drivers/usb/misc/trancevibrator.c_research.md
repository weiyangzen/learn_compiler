# Research: sources/linux/drivers/usb/misc/trancevibrator.c

## Purpose

`trancevibrator.c` is a small USB driver for the PlayStation 2 Trance Vibrator device. It binds to the ASCII Corporation vendor/product ID pair and exposes a sysfs `speed` attribute that sends a vendor control request to adjust vibration speed.

## Important APIs and Data Structures

- `struct trancevibrator` stores the `struct usb_device *udev` and cached `speed`.
- `speed_show` and `speed_store` implement the sysfs attribute.
- `DEVICE_ATTR_RW(speed)` and `ATTRIBUTE_GROUPS(tv)` attach the sysfs group through `usb_driver.dev_groups`.
- `tv_probe` allocates the per-interface state and stores it with `usb_set_intfdata`.
- `tv_disconnect` clears interface data and frees the state.

## Control Flow

On probe the driver allocates a zeroed `struct trancevibrator`, records the USB device pointer, and stores it on the interface. Userspace reads `speed` to get the cached value. Writes are parsed as decimal integers, clamped to 0 through 255, assigned to the cache, and then sent with `usb_control_msg` using request `0x01`, vendor type, OUT direction, recipient other, and the speed in `wValue`. If the control transfer fails, the old cached speed is restored and the error is returned. Disconnect removes the interface association and frees the allocation.

## Dependencies

The driver depends on the USB core, sysfs device attributes, `kstrtoint`, slab allocation, and vendor control transfer helpers. It has no dependency on endpoints because all device control is done through endpoint zero.

## Integration Points

- Binds through `MODULE_DEVICE_TABLE(usb, id_table)` for vendor `0x0b49`, product `0x064f`.
- Exposes `/sys/bus/usb/.../speed` through the USB driver's device groups.
- Sends control transfers directly to the USB device from sysfs context.

## Risks

There is no explicit locking around the cached `speed`, so concurrent sysfs writes can race at the cache/control-transfer level. `tv_probe` stores the raw `interface_to_usbdev` pointer without taking an extra USB device reference, relying on interface lifetime. The control request recipient is `USB_RECIP_OTHER`, which must match the hardware protocol; changes there would break device behavior.

## Test and Build Signals

Build signal is successful compilation as a USB misc module. Runtime signals are successful binding to the target VID/PID, appearance of the `speed` sysfs file, clamped speed values on readback, and successful vendor control messages. Failed writes return the USB control error and leave the previous speed cached.

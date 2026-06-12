# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-i2c.c

## Purpose
This file handles registration and teardown of a Linux I2C adapter for dvb-usb devices that advertise I2C adapter capability.

## Important APIs/Data Structures
- `dvb_usb_i2c_init` checks `DVB_USB_IS_AN_I2C_ADAPTER`, validates `d->props.i2c_algo`, fills `d->i2c_adap`, and calls `i2c_add_adapter`.
- `dvb_usb_i2c_exit` calls `i2c_del_adapter` when the device state says I2C was registered.
- `d->i2c_adap.name`, `.algo`, `.dev.parent`, and adapter private data are initialized from the device description and USB device.
- State bit `DVB_USB_STATE_I2C` records successful registration.

## Control Flow
The common init path calls `dvb_usb_i2c_init` after powering the device and before adapter/frontend setup. If the device does not advertise I2C capability, initialization is a no-op. If capability is present but no algorithm is specified, the function returns `-EINVAL`. On successful adapter registration, state is marked. Teardown checks the state bit before removing the adapter.

## Dependencies
The file includes `dvb-usb-common.h` and depends on Linux I2C core functions, device property capability bits, and device-specific `struct i2c_algorithm` implementations supplied by drivers such as DiBUSB, DigiTV, DTV5100, and DiB0700.

## Integration Points
Frontend and tuner attach callbacks use `&d->i2c_adap` to discover demods and tuners. The I2C adapter's private data points back to `struct dvb_usb_device`, letting device-specific algorithms reach USB state and mutexes.

## Risks
Marking a device as `DVB_USB_IS_AN_I2C_ADAPTER` without an algorithm fails probe. Incorrect parent device or adapter data would break I2C callbacks and sysfs topology. Teardown relies on the state bit; partial init paths must keep it accurate.

## Test/Build Signals
Runtime validation includes seeing an I2C adapter named after the device, successful demod/tuner attach over that adapter, clean `i2c_del_adapter` on disconnect, and correct no-op behavior for devices without I2C capability.

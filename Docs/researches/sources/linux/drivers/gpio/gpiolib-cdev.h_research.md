# Research: sources/linux/drivers/gpio/gpiolib-cdev.h

## Purpose
This header declares the minimal internal interface for registering and unregistering GPIO character devices.

## Important APIs/Data Structures
It forward-declares `struct gpio_device` and declares `gpiolib_cdev_register(struct gpio_chip *gc, dev_t devt)` plus `gpiolib_cdev_unregister(struct gpio_device *gdev)`. The functions are implemented in `gpiolib-cdev.c`.

## Control Flow
GPIO core code calls the register helper once a GPIO chip has a `gpio_device` and an allocated major/minor base. It calls the unregister helper during chip teardown to remove the character device and notify open userspace fds.

## Dependencies
The header uses `dev_t` from kernel types and references `struct gpio_chip` without locally forward-declaring it in this snapshot. It is intended for internal gpiolib compilation units that already know the GPIO chip type.

## Integration Points
This is the boundary between generic GPIO chip registration and the `/dev/gpiochipN` userspace ABI implementation.

## Risks
Because the header is intentionally small, any mismatch between declarations and the implementation will surface as build errors at GPIO core call sites. The missing local forward declaration for `struct gpio_chip` is harmless only if all includers provide it through other headers.

## Test/Build Signals
Successful builds of gpiolib with character-device support are the primary signal. Chip registration should create `/dev/gpiochipN`, and unregister should remove it and wake open fds with error/hangup behavior.

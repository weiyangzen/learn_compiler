# Research: sources/linux/drivers/media/pci/cx18/cx18-gpio.h

## Purpose
This header declares the cx18 GPIO initialization, GPIO logical subdevice registration, tuner reset callback, and reset selector enum.

## Important APIs/Data Structures
`enum cx18_gpio_reset_type` defines `CX18_GPIO_RESET_I2C`, `CX18_GPIO_RESET_Z8F0811`, and `CX18_GPIO_RESET_XC2028`. Public functions are `cx18_gpio_init()`, `cx18_gpio_register()`, and `cx18_reset_tuner_gpio()`.

## Control Flow
There is no executable flow. Probe and I2C/tuner setup call the declared functions to initialize GPIO state, register subdevices, and reset tuner hardware.

## Dependencies
The header relies on `struct cx18` being visible or forward-declared by the including context. Reset enum values are consumed by V4L2 subdevice `core.reset` calls.

## Integration Points
`cx18-driver.c` uses the init/register functions. `cx18-i2c.c` requests I2C reset through the GPIO reset controller. DVB and tuner setup paths use `cx18_reset_tuner_gpio()` for XC2028 devices.

## Risks
Enum values are used as command payloads for reset subdevice calls; changing them requires coordinated implementation updates. Function declarations must match callback signatures expected by tuner code.

## Test/Build Signals
Build confirms prototype compatibility. Runtime validation includes successful reset-controller registration and tuner/I2C recovery behavior.

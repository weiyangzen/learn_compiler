# Research: sources/linux/drivers/media/pci/ivtv/ivtv-gpio.h

## Purpose
`ivtv-gpio.h` declares the GPIO initialization and reset helper functions used by ivtv probe, tuner setup, and exported companion paths.

## Important APIs/Data Structures
- `int ivtv_gpio_init(struct ivtv *itv)` initializes card-specific GPIO state and registers a GPIO V4L2 subdevice when needed.
- `void ivtv_reset_ir_gpio(struct ivtv *itv)` resets PVR-150 IR GPIO hardware.
- `int ivtv_reset_tuner_gpio(void *dev, int component, int cmd, int value)` is a tuner callback used for XCeive reset commands.

## Control Flow
The header has no executable flow. The probe path calls `ivtv_gpio_init()` after MMIO mapping. Tuner setup may pass `ivtv_reset_tuner_gpio()` as a callback for XC2028 tuners. External users can call the exported IR reset helper.

## Dependencies
It assumes `struct ivtv` is visible from including code. The implementation depends on card GPIO descriptors and MMIO register access, but this header only declares the API.

## Integration Points
- Included by `ivtv-driver.c`, `ivtv-i2c.c`, and GPIO users.
- `ivtv-driver.c` exports `ivtv_reset_ir_gpio` and uses `ivtv_reset_tuner_gpio` in tuner setup.
- `ivtv-i2c.c` includes this header to access reset behavior in I2C-related tuner flows.

## Risks
Because `ivtv_reset_tuner_gpio()` is passed through a generic callback pointer, callers must provide the expected `dev` object. Calling these functions before GPIO/MMIO initialization can write invalid hardware addresses. Prototype drift would break tuner and driver initialization.

## Test/Build Signals
Compilation validates users of the declared functions. Runtime signals include successful GPIO initialization during probe, working tuner reset callbacks for XC2028, and no failures from IR reset calls on unsupported card types.

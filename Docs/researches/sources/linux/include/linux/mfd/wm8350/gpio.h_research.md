# Research: sources/linux/include/linux/mfd/wm8350/gpio.h

## Purpose
This header defines WM8350 GPIO register addresses, alternate-function constants for GPIO0-GPIO12, configuration value constants, GPIO interrupt/status masks, the GPIO configuration helper prototype, and the small GPIO child state structure.

## Important APIs/Data Structures
The key function is `wm8350_gpio_config(struct wm8350 *wm8350, int gpio, int dir, int func, int pol, int pull, int invert, int debounce)`. It configures direction, alternate function, polarity/output type, pull state, inversion, and debounce for one GPIO.

The macro API lists per-pin alternate functions, including power-on/off inputs, LDO enable, low-power inputs, reset outputs, 32 kHz/RTC/audio clocks, flash, microphone detect/short outputs, current-sink outputs, alternate I2C pins, and status outputs. It also defines direction, polarity, pull, inversion, debounce constants, register masks for debounce/pull/interrupt mode/direction/polarity/function/level, and `WM8350_IRQ_GPIO(x)` mapping GPIO pins into the global IRQ namespace.

`struct wm8350_gpio` stores the GPIO platform device pointer.

## Control Flow
The header has no implementation. The implied configuration flow is to select a GPIO number, validate its alternate function, update the function-select register nibble, then update direction, polarity/type, pull, inversion, and debounce registers. Interrupt users map a pin with `WM8350_IRQ_GPIO(x)`.

## Dependencies
It includes `<linux/platform_device.h>` and forward-declares `struct wm8350`. Register access and locking are provided by the WM8350 core.

## Integration Points
GPIO integrates with gpiolib through the child platform device, with IRQ handling through global IRQ numbers 50 and above, and with several hardware subsystems because GPIO pins can expose power, audio, clock, charger, flash, and I2C-related functions.

## Risks
Alternate-function values are pin-specific despite sharing numeric encodings; a valid value for one pin may be invalid for another. `WM8350_IRQ_GPIO(x)` is a macro with no bounds check, so callers must pass only GPIO0-GPIO12. Pull-up and pull-down settings are separate registers and should not be enabled inconsistently unless hardware explicitly supports it.

## Test/Build Signals
Build signals include successful GPIO child compilation and calls to `wm8350_gpio_config`. Runtime signals include GPIO controller registration, pin direction/function changes taking effect, level register reads matching external state, GPIO IRQs mapping to expected nested IRQs, and no unexpected conflicts with alternate hardware functions.

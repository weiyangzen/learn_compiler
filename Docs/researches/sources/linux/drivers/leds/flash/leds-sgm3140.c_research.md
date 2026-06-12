# Research: sources/linux/drivers/leds/flash/leds-sgm3140.c

## Purpose
This platform driver supports simple GPIO-controlled charge-pump flash LED devices including SGM3140, OCP8110, and RT5033 LED variants. It provides binary torch brightness, flash strobe with a software timeout timer, regulator control, LED flash class registration, and optional V4L2 flash support.

## Important APIs/Data Structures
- `struct sgm3140` stores the LED flash class device, V4L2 handle, powerdown timer, flash and enable GPIOs, input regulator, enabled state, current timeout, and maximum timeout.
- Flash callbacks are `sgm3140_strobe_set`, `sgm3140_strobe_get`, and `sgm3140_timeout_set`.
- LED callback `sgm3140_brightness_set` implements torch on/off behavior.
- `sgm3140_powerdown_timer` disables GPIOs and regulator when a flash timeout expires.
- `sgm3140_init_flash_timeout` initializes LED flash timeout settings.

## Control Flow
Probe allocates state, claims `flash` and `enable` GPIOs, gets the `vin` regulator, fetches the first child fwnode, reads or defaults `flash-max-timeout-us`, initializes the current timeout and timer, configures LED flash callbacks and binary brightness, registers the LED flash class device, initializes V4L2 config, and creates a V4L2 flash subdevice. Torch mode enables the regulator, drives flash low and enable high. Flash mode enables the regulator, drives both flash and enable high, and arms the timer. Disable paths clear GPIOs and disable the regulator.

## Dependencies
The driver depends on `GPIOLIB`, regulator framework, platform devices, firmware child nodes, timers, LED flash class, and optional V4L2 flash LED class. Kconfig only applies the V4L2 compatibility guard, so build dependencies come from included framework availability.

## Integration Points
OF compatibles are `ocs,ocp8110`, `richtek,rt5033-led`, and `sgmicro,sgm3140`. Resources are named `flash-gpios`, `enable-gpios`, and `vin`; the child LED node may provide `flash-max-timeout-us`.

## Risks
Brightness is binary (`LED_ON` or off), so callers expecting analog torch intensity will not get graded control. Regulator enable/disable errors propagate and can leave `enabled` state unchanged. The timer callback disables the regulator outside the explicit strobe path, so power sequencing changes must consider timer context. Probe error handling puts the child fwnode only on some error paths.

## Test/Build Signals
Build with `CONFIG_LEDS_SGM3140`. Runtime signals include GPIO/regulator acquisition, LED flash class registration, V4L2 subdevice creation when enabled, torch mode toggling only enable GPIO, flash mode toggling both GPIOs, and timeout-driven powerdown through `powerdown_timer`.

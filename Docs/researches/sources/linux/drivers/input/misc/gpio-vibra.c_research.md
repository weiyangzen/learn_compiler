# Research: sources/linux/drivers/input/misc/gpio-vibra.c

## Purpose
`gpio-vibra.c` implements a generic GPIO-controlled vibrator. It exposes a memless `FF_RUMBLE` input device and turns a regulator plus GPIO on or off according to rumble magnitude.

## Important APIs/Data Structures
`struct gpio_vibrator` stores the input device, enable GPIO, `vcc` regulator, playback work item, and booleans tracking requested running state and regulator state. The driver uses `devm_regulator_get()`, `devm_gpiod_get()`, `input_ff_create_memless()`, and workqueue scheduling.

## Control Flow
Probe allocates state and input, obtains the `vcc` regulator and `enable` GPIO, initializes work, sets input name/bus/close callback, enables `FF_RUMBLE`, creates the memless FF device, registers input, and stores platform drvdata.

`gpio_vibrator_play_effect()` chooses strong magnitude or weak magnitude and stores a boolean running state, then schedules work. `gpio_vibrator_play_work()` calls `gpio_vibrator_start()` when running or `gpio_vibrator_stop()` otherwise. Start enables the regulator once and asserts the GPIO; stop deasserts GPIO and disables the regulator if it was on. Close and suspend cancel work and stop active vibration; resume restarts if `running` was true.

## Dependencies
Dependencies include platform devices, GPIO consumer API, regulator framework, input FF, workqueues, OF matching, and PM sleep helpers.

## Integration Points
The platform driver name and module alias are `gpio-vibrator`; OF compatible is `gpio-vibrator`. Firmware must provide a `vcc` regulator and an `enable` GPIO.

## Risks
Magnitude is binary; strength is not represented. Regulator enable failure leaves the GPIO off but the requested `running` state remains true, so later resume/work can retry. Suspend stops the hardware but preserves `running`, causing resume to restart an effect that was active before suspend.

## Test/Build Signals
Build requires regulator, GPIO, platform, and input FF support. Runtime validation includes `FF_RUMBLE` turning the regulator/GPIO on for nonzero magnitude, off for zero/close, and correct stop/restart behavior across suspend/resume.

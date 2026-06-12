# Research: sources/linux/drivers/input/touchscreen/wm97xx-core.c

## Purpose
This file is the shared core for WM9705, WM9712, and WM9713 AC97 touchscreen codecs. It provides AC97 register access, AUX ADC and GPIO helper APIs, input device registration, pen IRQ/polling logic, machine-operation integration, battery child registration, and PM handling.

## Important APIs/Data Structures
- Exported helpers `wm97xx_reg_read()`, `wm97xx_reg_write()`, `wm97xx_read_aux_adc()`, `wm97xx_get_gpio()`, `wm97xx_set_gpio()`, `wm97xx_config_gpio()`, and `wm97xx_set_suspend_mode()` provide external access to codec services.
- `wm97xx_read_samples()` calls codec or machine sampling hooks and reports input events.
- `wm97xx_ts_reader()` is the delayed work loop for polling while the pen is down or no pen IRQ exists.
- `wm97xx_register_touch()` creates the input device and a `wm97xx-touch` child platform device.
- `_wm97xx_probe()` detects the codec id and selects `wm9705_codec`, `wm9712_codec`, or `wm9713_codec`.
- `wm97xx_register_mach_ops()` and `wm97xx_unregister_mach_ops()` attach board-specific acceleration operations.

## Control Flow
Probe allocates `struct wm97xx`, validates the AC97 vendor id, selects a codec implementation, initializes physical codec settings, caches GPIO state, registers input, and adds a battery child. Input open allocates a workqueue, enables the codec digitizer and optional acceleration, initializes delayed work, and either requests a pen IRQ or starts polling. The reader reports press, move, pressure, release, and adaptive polling interval changes. Close frees IRQs, cancels work, destroys the workqueue, and disables digitizer paths.

## Dependencies
The core depends on AC97 bus or WM97xx MFD platform data, codec operation tables exported from the three codec files, Linux input, workqueues, IRQs, PM, platform devices, and public WM97xx headers.

## Integration Points
It can bind as an AC97 bus driver or as a platform MFD child named `wm97xx-ts`. It creates child devices `wm97xx-touch` and `wm97xx-battery`, exports GPIO/AUX APIs for other drivers, and accepts machine operations for accelerated coordinate streaming.

## Risks
The core has several shared state machines: pen IRQ polarity, delayed polling, accelerated mode callbacks, and suspend register caching. Incorrect machine operations can break continuous mode or IRQ behavior. Module parameters define input min/max/fuzz globally, so board calibration must match the loaded settings.

## Test/Build Signals
Build with at least one codec implementation and AC97 or MFD support. Runtime signals include codec detection, input registration, pen IRQ or polling operation, AUX ADC reads, GPIO helper behavior, child platform devices, and suspend/resume with digitizer register restoration.

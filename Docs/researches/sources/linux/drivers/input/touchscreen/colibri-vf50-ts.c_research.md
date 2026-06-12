# Research: sources/linux/drivers/input/touchscreen/colibri-vf50-ts.c

## Purpose

This file implements the Toradex Colibri VF50 resistive touchscreen platform driver. It drives the four touchscreen plates through GPIOs, samples four IIO ADC channels for X/Y/Z measurements, converts those readings into single-touch input events, and arms a pen-detect IRQ when the input device is opened.

## Important APIs/Data Structures

- `struct vf50_touch_device` stores the platform device, input device, IIO channels, four plate GPIO descriptors, pen IRQ, pressure threshold, and stop flag.
- `adc_ts_measure()` enables a positive/negative plate pair, waits for settling, averages five raw IIO readings, and turns the plates off.
- `vf50_ts_irq_bh()` is the threaded interrupt path that repeatedly samples X, Y, Z1, and Z2 while pressure remains above `vf50-ts-min-pressure`.
- `vf50_ts_open()` and `vf50_ts_close()` control touch detection lifetime through the input open/close hooks.
- `vf50_ts_probe()` binds ADC channels, GPIOs, input capabilities, and the threaded IRQ.

## Control Flow

Probe obtains all IIO channels and requires exactly four channels, reads the `vf50-ts-min-pressure` device-tree property, allocates an input device, registers ABS_X/ABS_Y/ABS_PRESSURE plus BTN_TOUCH, then requests GPIOs and the pen IRQ. Opening the input device clears `stop_touchscreen` and calls `vf50_ts_enable_touch_detection()`, which drives YM, selects the idle pinctrl state for pull-up detection, and waits for stabilization. When the IRQ fires, the threaded handler disables detection, switches pinctrl back to default ADC muxing, loops through measurements, computes pressure from X/Z1/Z2, discards the first valid sample, reports position and pressure, and sleeps between samples. On low pressure, read error, or close, it reports release and re-enables pen detection. Close sets the stop flag, synchronizes the IRQ, disables YM, and restores default pinctrl.

## Dependencies

- IIO consumer API for ADC channel acquisition and raw sampling.
- GPIO descriptor API for plate drive lines.
- Pinctrl PM states for switching between ADC muxing and idle pull-up detection.
- Linux input core for absolute single-touch events.
- Platform device and OF matching via `toradex,vf50-touchscreen`.

## Integration Points

- Board description must provide four ADC channels, `xp`, `xm`, `yp`, and `ym` GPIOs, a pen IRQ, and the minimum pressure property.
- Runtime input consumers see a host-bus device named `colibri-vf50-ts` with ABS_X, ABS_Y, ABS_PRESSURE, and BTN_TOUCH.
- Pinctrl state definitions are part of the hardware contract because detection and ADC sampling use different mux states.

## Risks

- The pressure formula depends on valid Z1 and X readings; noisy or low readings are guarded but can still cause early release reports.
- The IRQ thread polls until release, so an incorrect pressure threshold can keep the handler active for too long or suppress valid touches.
- Close relies on a memory barrier plus `synchronize_irq()` to stop the sampling loop cleanly.
- Missing or misordered ADC channels are rejected only by count, not by semantic channel identity.

## Test/Build Signals

- Build signal: the file registers `vf50_touch_driver` through `module_platform_driver()`.
- Probe signal: successful binding requires four IIO channels, all four GPIOs, the pressure property, and a valid platform IRQ.
- Runtime signal: opening the input node should arm pen detection; touches should emit ABS_X/ABS_Y/ABS_PRESSURE with BTN_TOUCH down/up.
- Debug signal: `dev_dbg()` in the IRQ thread prints raw X/Y/Z1/Z2/pressure values when dynamic debug is enabled.

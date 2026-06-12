# Research: sources/linux/drivers/leds/leds-wm831x-status.c

## Purpose
This platform driver exposes WM831x PMIC status LEDs. It supports steady brightness, limited hardware blink timings, and a custom `src` sysfs attribute selecting the LED signal source.

## Important APIs/Data Structures
`struct wm831x_status` stores the LED class device, parent WM831x pointer, mutex, spinlock, control register address/value cache, blink fields, source selection, and brightness. Platform data is read from `struct wm831x_pdata` and `struct wm831x_status_pdata`.

## Control Flow
Probe obtains the register resource, allocates state, reads platform data or defaults, initializes locks, caches the current hardware register, derives initial brightness/source, configures class callbacks/groups, and registers the LED. Brightness set updates cached brightness, clears blink on off, and calls `wm831x_status_set()`. Blink set validates supported delay-on values and duty ratios, updates blink encodings, and writes the control register. The `src` attribute shows and stores one of `otp`, `power`, `charger`, or `soft`.

## Dependencies
The file depends on the WM831x MFD core/status register definitions, platform resources, LED class, sysfs attribute groups, mutexes, and spinlocks.

## Integration Points
WM831x MFD child devices provide IORESOURCE_REG and optional platform data. LED sysfs includes standard brightness/blink plus driver-specific source selection.

## Risks
Blink support is limited to exact delay values and off/on ratios. `wm831x_status_set()` does not check the return from `wm831x_reg_write()`. The expression computing `id` references `chip_pdata->status` in `ARRAY_SIZE()` before `chip_pdata` is assigned, relying on compile-time type behavior. Source stores ignore invalid strings but still return full size.

## Test/Build Signals
Build with WM831x MFD headers. Runtime tests should cover platform data preservation/defaults, brightness off clearing blink, supported and unsupported blink timings, `src` sysfs reads/writes, and remove unregistering.

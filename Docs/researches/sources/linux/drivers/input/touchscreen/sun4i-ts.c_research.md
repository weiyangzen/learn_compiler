# Research: sources/linux/drivers/input/touchscreen/sun4i-ts.c

## Purpose
`sun4i-ts.c` supports the Allwinner sun4i/sun5i/sun6i resistive touchscreen controller and its integrated temperature sensor. It intentionally reports reliable single-touch input only and also registers hwmon and thermal-zone temperature interfaces.

## Important APIs/Data Structures
`struct sun4i_ts_data` holds the device, optional input device, MMIO base, IRQ, FIFO ignore flag, last temperature sample, and temperature conversion parameters. Register constants cover touch control, FIFO/interrupt status, touch data, and temperature data. The driver uses MMIO `readl()`/`writel()`, `devm_platform_ioremap_resource()`, `devm_hwmon_device_register_with_groups()`, and `devm_thermal_of_zone_register()`.

## Control Flow
Probe allocates state, selects temperature conversion parameters by compatible, optionally allocates an input device if `allwinner,ts-attached` is present, maps registers, requests IRQ, programs ADC clock/sample settings, sensitivity, filtering, temperature period, stylus debounce, and touch mode, registers hwmon and thermal interfaces, enables temperature IRQs, and registers input if attached. The IRQ handler reads interrupt status, stores temperature data when pending, handles input FIFO data and touch-up events if an input device exists, then clears pending bits. Input open enables data/up IRQs and flushes FIFO; close leaves only temperature IRQs active.

## Dependencies
The driver depends on platform MMIO resources, OF compatible matching, IRQs, input core, hwmon, thermal OF integration, and Allwinner controller register semantics. Touch input is conditional on a device-tree property; the thermal function remains available without an attached panel.

## Integration Points
It registers as platform driver `sun4i-ts` for `allwinner,sun4i-a10-ts`, `allwinner,sun5i-a13-ts`, and `allwinner,sun6i-a31-ts`. It exposes hwmon attributes `temp1_input` and `temp1_label`, a thermal zone sensor, and optionally a single-touch input device with ABS_X/Y and BTN_TOUCH. Optional OF properties tune sensitivity and filter type.

## Risks
The first FIFO sample after an up event is marked unreliable and intentionally skipped via `ignore_fifo_data`; incorrect state could drop a valid first touch. Temperature conversion formulas are partly empirical or undocumented, especially for non-A10/A31 variants. The controller can detect dual touch, but this driver avoids reporting it due to poor coordinate quality. Remove explicitly unregisters input before disabling IRQs to avoid open/close changing masks.

## Test/Build Signals
Build with SUN4I touchscreen, hwmon, thermal, platform OF, and input support. Runtime tests should cover temperature-only operation, attached touchscreen operation, IRQ clearing, input open/close mask changes, touch-up skip behavior, hwmon/thermal reads after first temperature IRQ, and compatible-specific temperature conversion.

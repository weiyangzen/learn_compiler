# Research: sources/linux/include/linux/mfd/wm831x/auxadc.h

## Purpose
This header defines the WM831x auxiliary ADC register fields, ADC source enum, calibration constants, and read APIs.

## Important APIs/data structures
Macros describe AuxADC data source/data fields, control bits for enable/conversion/sleep/force/rate, source-selection bits for internal and external measurements, comparator status/enable bits, and four comparator source/threshold fields. `enum wm831x_auxadc` maps logical inputs such as calibration, backup battery, wall, battery, USB, SYSVDD, battery/chip temperature, and AUX1-4 to hardware source numbers. APIs are `wm831x_auxadc_read()` and `wm831x_auxadc_read_uv()`.

## Control flow
Callers request an input; implementation selects the source, enables conversion, waits for data, and returns raw or microvolt-scaled results. Comparator configuration is represented by masks but not accessor functions here.

## Dependencies
It forward declares `struct wm831x`; the implementation depends on the WM831x core register access and locking.

## Integration points
Battery, power-supply, hwmon/thermal, and board-monitoring code integrate via the read APIs. `core.h` includes this header and stores an auxadc read function pointer.

## Risks
Raw and microvolt APIs have different units; callers must not mix them. Calibration constants are fixed macros, so variant-specific calibration must be handled in implementation if needed.

## Test/build signals
Build signals include successful inclusion by WM831x core and consumers. Runtime signals include valid raw readings, plausible microvolt scaling, source ID matching in data, and serialized ADC access.

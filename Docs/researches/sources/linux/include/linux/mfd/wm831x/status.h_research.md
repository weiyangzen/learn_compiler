# Research: sources/linux/include/linux/mfd/wm831x/status.h

## Purpose
This header defines the register fields for WM831x status LEDs. It exposes the bit layout used to select an LED source, operating mode, sequence length, duration, and duty cycle.

## Important APIs/Data Structures
There are no functions or structs. The data API is a compact set of field macros: `WM831X_LED_SRC_MASK`, `WM831X_LED_MODE_MASK`, `WM831X_LED_SEQ_LEN_MASK`, `WM831X_LED_DUR_MASK`, and `WM831X_LED_DUTY_CYC_MASK`, each with shift and width definitions.

## Control Flow
The header has no executable flow. The implied flow is that a status LED driver reads platform defaults, builds a register value from these masks, and writes the LED control register through the WM831x core. Runtime LED behavior then follows the hardware sequencer.

## Dependencies
The file has no includes and is self-contained. It depends conceptually on `pdata.h` for source-selection policy and on a WM831x LED/status driver for register I/O.

## Integration Points
The field macros integrate with `enum wm831x_status_src` and `struct wm831x_status_pdata` from the platform-data header. They also connect to LED class devices and trigger names supplied by board data.

## Risks
The source values in platform data are documented as register values plus one, allowing zero to mean preserve. Consumers must translate that convention before placing values in `LED_SRC`. The small two-bit fields make out-of-range values easy to truncate if validation is missing.

## Test/Build Signals
Build coverage comes from the WM831x status LED driver. Runtime signals include LED class device registration, default trigger application, preserved hardware settings when requested, and visible blink/on/off behavior matching the configured mode and duty-cycle fields.

# Research: sources/linux/include/linux/mfd/wm831x/pdata.h

## Purpose
This header defines board/platform data for WM831x devices. It lets board code describe non-discoverable configuration such as GPIO defaults, IRQ polarity mode, regulator init data, battery/backup charger policy, watchdog actions, touch IRQs, status LEDs, current sinks, and initialization callbacks.

## Important APIs/Data Structures
The key aggregate is `struct wm831x_pdata`. It carries chip numbering, `pre_init` and `post_init` callbacks, booleans for IRQ CMOS mode, touchscreen disablement, and soft shutdown, base numbers for IRQ and GPIO, GPIO defaults, and pointers to subsystem-specific platform data.

Supporting structures include `wm831x_backlight_pdata`, `wm831x_backup_pdata`, `wm831x_battery_pdata`, `wm831x_buckv_pdata`, `wm831x_status_pdata`, `wm831x_touch_pdata`, and `wm831x_watchdog_pdata`. `enum wm831x_status_src` encodes status LED source selection, while `enum wm831x_watchdog_action` encodes none, interrupt, reset, or wake behavior. Array size macros define two status LEDs, four DCDCs, two EPEs, eleven LDOs, two ISINKs, and sixteen GPIOs.

## Control Flow
The file itself has no executable flow. The implied initialization flow is: the core receives `struct wm831x_pdata`, calls `pre_init`, configures core policy such as IRQ and GPIO bases, registers child devices with the nested platform data pointers, and then calls `post_init`. Child drivers read only the subsection they own.

## Dependencies
The header forward-declares `struct wm831x` and `struct regulator_init_data`. It uses `bool`, so practical users rely on kernel type headers already included before or through adjacent WM831x headers.

## Integration Points
The regulator arrays integrate with Linux regulator-machine constraints. Touch data integrates with IRQ handling through explicit IRQ numbers and flags. Status LED data integrates with LED triggers. Watchdog data links platform policy to watchdog register action fields. GPIO defaults use `WM831X_GPIO_CONFIGURE` as an out-of-band flag above the 16-bit register value space.

## Risks
Most fields are plain `int` and are documented with units in comments; callers must supply values in the expected units. Sparse or null arrays are meaningful and must be handled by child drivers. Invalid `irq_base` or `gpio_base` values can break integration with global Linux IRQ/GPIO numbering on older board-data paths.

## Test/Build Signals
Build signals include board files compiling with the structure definitions and regulator init pointers. Runtime signals include child devices probing with expected platform data, GPIO defaults applying only when marked configured, and watchdog/status/touch behavior matching board policy.

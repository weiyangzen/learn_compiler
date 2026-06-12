# Research: sources/linux/drivers/input/touchscreen/wm831x-ts.c

## Purpose
This file implements the touchscreen driver for Wolfson WM831x PMICs. It programs PMIC touch registers, switches between pen-detect and data IRQ modes, and reports X/Y plus optional pressure through the input subsystem.

## Important APIs/Data Structures
- Register bit macros define `WM831X_TOUCH_CONTROL_*`, data-ready flags, pen-down bits, five-wire mode, current selection, and data masks.
- `struct wm831x_ts` stores the input device, parent WM831x device, data and pen-down IRQs, pressure capability, current pen state, and deferred IRQ-switch work.
- `wm831x_ts_pen_down_irq()` starts data collection when pen down is detected.
- `wm831x_ts_data_irq()` reads X/Y/Z samples, reports touch state, and switches back to pen-detect mode on release.
- `wm831x_ts_input_open()` and `wm831x_ts_input_close()` enable/disable the touch controller and quiesce IRQ work.

## Control Flow
Probe obtains IRQs from the WM831x IRQ controller or platform data, configures pressure/five-wire/current/rate settings, requests a disabled data IRQ and enabled pen-down IRQ, sets input capabilities, and registers input. A pen-down IRQ disables pen detection, enables X/Y/Z acquisition, and schedules work to enable the data IRQ. Data IRQs read samples until any sample reports pen-up, then disable data conversion, report release, flush pending data, and schedule work to re-enable pen-detect IRQ.

## Dependencies
The driver depends on the WM831x MFD core, WM831x IRQ definitions, platform data, threaded IRQs, workqueues, and input core. It is a platform driver named `wm831x-touch`.

## Integration Points
It is instantiated by the WM831x parent device and uses parent platform data for optional direct IRQs, IRQ flags, five-wire mode, pressure enablement, and current selection. It registers `WM831x touchscreen` as the input device.

## Risks
The two-IRQ mode switch requires careful disable/enable ordering and deferred work to avoid IRQ storms. Five-wire mode cannot report pressure, and conflicting platform data is only warned about. Close must synchronize both IRQs and flush work to prevent use after shutdown.

## Test/Build Signals
Build with WM831x MFD and touchscreen support. Runtime signals include successful request of both IRQs, correct IRQ switching on touch/release, optional pressure axis when configured, and clean open/close without pending work or IRQ warnings.

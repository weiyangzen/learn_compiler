# Research: sources/linux/drivers/power/supply/wm97xx_battery.c

## Purpose
This platform driver reports battery voltage, temperature, and optional charge status for WM97xx-based systems using AUX ADC channels and an optional GPIO charge indicator.

## Important APIs and Data Structures
- Global `bat_psy`, `bat_psy_desc`, `bat_work`, `charge_gpiod`, and `bat_status` hold the single supported battery instance.
- `struct wm97xx_batt_pdata` provides ADC channel IDs, scaling factors, voltage bounds, battery technology, and optional battery name.
- The property list is dynamically allocated based on which platform-data fields are valid.
- `wm97xx_bat_update()` samples charge GPIO state and emits change notifications on status transitions.

## Control Flow
Probe validates platform data and singleton device ID, obtains an optional charge GPIO, counts and allocates supported properties, initializes work, selects the battery name, registers the power supply, schedules an initial status update, and requests a GPIO IRQ if available. Property reads return platform constants or scaled WM97xx AUX ADC values. External power changes and GPIO IRQs schedule work. Suspend flushes work; resume schedules a new update. Remove frees the GPIO IRQ and cancels work.

## Dependencies
The driver depends on WM97xx core AUX ADC access, platform data, GPIO descriptor APIs, optional GPIO IRQ support, workqueues, PM hooks, and the power-supply core.

## Integration Points
It binds as `wm97xx-battery` and expects the WM97xx parent device as `bat_ps->dev.parent`. It uses a platform-specific charge GPIO named by the unnamed GPIO lookup and exposes the configured battery name or `wm97xx-batt`.

## Risks
The implementation uses global state and rejects multiple instances via `dev->id != -1`; it is not multi-device safe. Charge GPIO polarity is interpreted directly as discharging when high and charging when low, so board GPIO flags must be correct. ADC scaling and property availability depend entirely on platform data.

## Test and Build Signals
Build requires WM97xx, GPIO, IRQ, PM, and power-supply APIs. Runtime tests should cover dynamic property list construction, AUX ADC scaling, optional missing GPIO behavior, GPIO IRQ state transitions, suspend/resume work behavior, and singleton enforcement.

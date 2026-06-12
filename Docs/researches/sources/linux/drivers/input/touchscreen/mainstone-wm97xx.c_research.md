# Research: sources/linux/drivers/input/touchscreen/mainstone-wm97xx.c

## Purpose

This file supplies Mainstone/PXA accelerated machine operations for WM97xx AC97 touchscreen codecs. It is not a standalone input device; it registers continuous touch sampling callbacks with the generic `wm97xx` core.

## Important APIs/Data Structures

- `struct continuous` maps codec IDs and continuous-mode codes to read batch sizes and sample rates.
- Module parameters `cont_rate`, `pen_int`, `pressure`, and `ac97_touch_slot` control sampling, pen detection, pressure reporting, and AC97 slot selection.
- `wm97xx_acc_pen_down()` drains AC97 MODR samples, validates X/Y/pressure ADC selectors, and reports input events through `wm->input_dev`.
- `wm97xx_acc_startup()` selects a supported continuous mode and configures optional pen IRQ GPIO/GPIO routing.
- `mainstone_mach_ops` is the `struct wm97xx_mach_ops` registered with the core.

## Control Flow

Probe obtains the `struct wm97xx` from platform data and registers `mainstone_mach_ops`. Startup checks that an AC97 codec exists, chooses a continuous sampling index for the codec and requested rate, assigns accelerated rate and slot, optionally maps the touch GPIO to a pen IRQ, and configures codec GPIOs for WM9712/WM9713 interrupt routing. During sampling, the core calls `wm97xx_acc_pen_down()`, which reads X/Y/pressure tuples until the configured read count is met or the samples are invalid. Remove unregisters the machine operations.

## Dependencies

The driver depends on the WM97xx core, PXA AC97 helper functions, GPIO descriptors, IRQ configuration, PXA CPU detection helpers, module parameters, and machine type support.

## Integration Points

It binds to platform device `wm97xx-touch`, sharing the same platform data object as the WM97xx core. It integrates through `wm97xx_register_mach_ops()` and reports through the input device owned by the core. Board wiring determines whether polling or pen interrupt mode is usable.

## Risks

The driver uses global module-parameter state and a global IRQ GPIO descriptor, so it is effectively board/single-device oriented. AC97 FIFO timing is fragile: repeated identical samples trigger retry logic and eventual pen-up classification. Pressure reporting is optional and changes tuple validation. Unsupported codec IDs or GPIO routing can silently force polling.

## Test/Build Signals

Build requires WM97xx, PXA AC97, GPIO, and relevant PXA CPU helpers. Runtime signals include successful registration of machine ops, selected samples/sec logging, valid X/Y/pressure events through the WM97xx input device, and fallback to polling if pen IRQ acquisition/configuration fails.

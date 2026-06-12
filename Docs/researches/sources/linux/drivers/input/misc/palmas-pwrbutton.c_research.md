# Research: sources/linux/drivers/input/misc/palmas-pwrbutton.c

## Purpose
This file implements the TI Palmas PMIC power-button input driver. It reports key press IRQs immediately, polls a line-state register with delayed work to detect release, and programs long-press shutdown and debounce timing from device-tree properties.

## Important APIs/Data Structures
`struct palmas_pwron` stores the parent `struct palmas`, input device, delayed work, and IRQ. `struct palmas_pwron_config` stores encoded long-press and debounce values. `palmas_pwron_params_ofinit()` maps human-readable properties to hardware indices for long-press seconds and debounce milliseconds.

## Control Flow
`palmas_pwron_probe()` parses DT parameters, allocates private/input objects manually, configures `KEY_POWER`, writes `PALMAS_LONG_PRESS_KEY` fields with `palmas_update_bits()`, initializes delayed work, gets the IRQ, requests a threaded high/low IRQ, registers input, stores driver data, and enables wakeup. `pwron_irq()` reports press, triggers a wakeup event, syncs input, and schedules delayed release polling. `palmas_power_button_work()` reads `PALMAS_INT1_LINE_STATE`; if bit 1 indicates release, it reports release, otherwise it requeues itself after 20 ms.

Suspend cancels pending release work and enables IRQ wake when allowed; resume disables IRQ wake. Remove frees the IRQ, cancels work, unregisters input, and frees memory.

## Dependencies
The driver depends on the Palmas MFD API, platform IRQs, delayed work, input core, OF property parsing, and PM sleep helpers. It matches `ti,palmas-pwrbutton` when OF is enabled and also provides a platform alias.

## Integration Points
Device-tree properties `ti,palmas-long-press-seconds` and `ti,palmas-pwron-debounce-milli-seconds` tune PMIC behavior. The parent Palmas MFD handles register access and interrupt routing. User space receives `palmas_pwron/input0` as a power key.

## Risks
Release detection is polling-based, so missed work scheduling or register-read failure can leave the key logically pressed. Manual allocation and IRQ/work cleanup must stay balanced. The DT parser clamps to the first supported value greater than or equal to the requested value, so exact timing may differ from firmware input.

## Test/Build Signals
Build hooks include `MODULE_DEVICE_TABLE(of, of_palmas_pwr_match)`, `MODULE_ALIAS("platform:palmas-pwrbutton")`, and `module_platform_driver(palmas_pwron_driver)`. Testing should cover DT timing encodings, press IRQ, delayed release, held button requeueing, register read failures, suspend/resume wake IRQ, and remove with work pending.

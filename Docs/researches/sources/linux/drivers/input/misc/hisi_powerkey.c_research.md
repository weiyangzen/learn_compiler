# Research: sources/linux/drivers/input/misc/hisi_powerkey.c

## Purpose
`hisi_powerkey.c` reports Hisilicon HI65xx PMIC power-key events. It emits `KEY_POWER` for down/up interrupts and toggles `KEY_RESTART` on the held-for-four-seconds interrupt.

## Important APIs/Data Structures
The driver uses a static `hi65xx_irq_info[]` table mapping IRQ resource names to handlers: `down`, `up`, and `hold 4s`. It has no private data structure beyond the input device passed as IRQ data.

Input events are emitted with `input_report_key()` and `input_sync()`. Wakeups use `pm_wakeup_dev_event()` for press and `pm_wakeup_event()` for release/hold.

## Control Flow
Probe allocates an input device, sets its name/phys path, enables `KEY_POWER` and `KEY_RESTART`, loops over the IRQ info table to fetch each named IRQ and request it with `devm_request_any_context_irq()`, registers input, and enables device wakeup.

The down handler reports `KEY_POWER=1`; the up handler reports `KEY_POWER=0`; the hold handler toggles the current `KEY_RESTART` state based on `input->key` and reports the new value.

## Dependencies
Dependencies include platform devices, named IRQ resources, input core, interrupt handling, wakeup helpers, and module infrastructure.

## Integration Points
The platform driver name is `hi65xx-powerkey`. The parent/platform description must provide IRQs named exactly `down`, `up`, and `hold 4s`.

## Risks
`KEY_RESTART` is toggled rather than reported as a press/release pair, so user-space interpretation depends on receiving both toggle edges or treating it as a switch-like key. There is no debounce or register-status confirmation. Missing any named IRQ fails probe.

## Test/Build Signals
Build requires platform IRQ and input support. Runtime validation should trace evdev events for down/up power transitions and hold-triggered `KEY_RESTART` toggles, plus wakeup behavior over the four-second held interval.

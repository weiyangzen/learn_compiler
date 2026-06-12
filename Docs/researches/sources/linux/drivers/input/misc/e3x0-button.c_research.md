# Research: sources/linux/drivers/input/misc/e3x0-button.c

## Purpose
`e3x0-button.c` reports the power button on NI/Ettus USRP E3x0 devices. It maps separate press and release IRQs to `KEY_POWER` events and supports wake from suspend on the press IRQ.

## Important APIs/Data Structures
The driver is intentionally small and stores no private struct; the input device pointer is passed as IRQ data. It uses `devm_input_allocate_device()`, `devm_request_irq()`, `platform_get_irq_byname()`, `input_set_capability()`, `pm_wakeup_event()`, `enable_irq_wake()`, and `disable_irq_wake()`.

## Control Flow
`e3x0_button_probe()` obtains two named IRQs, `press` and `release`, allocates an input device, sets `KEY_POWER` capability, requests both IRQs, registers input, and marks the device wake-capable. The press handler reports `KEY_POWER=1`, triggers a wakeup event, and syncs; the release handler reports `KEY_POWER=0` and syncs.

Suspend enables wake on the `press` IRQ when the device may wake the system; resume disables it.

## Dependencies
Dependencies include platform device/IRQ support, input core, OF matching, PM wakeup support, and interrupt handling.

## Integration Points
OF compatible is `ettus,e3x0-button`; platform driver name and module alias are `e3x0-button`. The device tree must provide IRQ resources named `press` and `release`.

## Risks
Because press and release are separate interrupts, missing or misordered IRQ resources can leave the key logically stuck. Suspend/resume calls `platform_get_irq_byname()` without checking the return value before wake enable/disable. There is no debounce or status read, so IRQ hardware must provide clean edges.

## Test/Build Signals
Build needs platform/input/OF support. Runtime validation is straightforward: evdev should show `KEY_POWER` press on the `press` IRQ and release on `release`; wake-from-suspend should work via the press interrupt.

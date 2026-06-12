# Research: sources/linux/drivers/platform/x86/lenovo/yogabook.c

## Purpose
This driver switches Lenovo Yoga Book keyboard-half hardware between capacitive touch keyboard and Wacom digitizer modes. It supports Windows models through WMI and Android models through a platform driver.

## Important APIs/Data Structures
`struct yogabook_data` stores ACPI/device references, GPIOs, IRQs, LEDs, PWM, work item, mode flags, and the model-specific keyboard-backlight setter. Flags track keyboard on, digitizer on, digitizer mode, tablet mode, and suspend. Shared functions implement mode switching, LED brightness, suspend/resume, and cleanup.

## Control Flow
The shared `yogabook_work()` computes desired keyboard/digitizer state from tablet and digitizer flags, releases drivers for inactive devices, reprobes active devices, and updates backlight/pen LEDs. WMI notify toggles digitizer mode; platform IRQ toggles it from `pen_touch_event`; backside hall IRQ updates tablet mode. WMI probe finds ACPI Goodix/Wacom nodes and calls `KBLC()` for backlight. Platform probe finds I2C devices, uses GPIO/PWM backlight, and requests the pen-touch IRQ.

## Dependencies
It depends on ACPI, WMI, GPIO descriptor lookup tables, I2C device lookup, IRQs, LEDs, PWM, workqueues, and device driver bind/reprobe APIs.

## Integration Points
WMI GUID `243FEC1D-1963-41C1-8100-06A9D82A94B4` handles Windows model mode-button events. Platform alias `yogabook-touch-kbd-digitizer-switch` handles Android models. The LED class exposes keyboard backlight as `ybwmi::kbd_backlight` or `yogabook::kbd_backlight`.

## Risks
The driver deliberately binds and unbinds other device drivers, so ordering and device references are critical. Work is used to avoid ACPI deadlocks from notify context. Remove attempts to reprobe any disabled device; failures leave warnings. Suspend blocks mode work and turns off active keyboard backlight.

## Test/Build Signals
Build signals include WMI and platform init registering together. Runtime tests should cover WMI and platform probe paths, mode toggles, tablet hall transitions, keyboard backlight controls, suspend/resume, and reprobe behavior for keyboard and digitizer devices.

# Research: sources/linux/drivers/input/misc/wm831x-on.c

## Purpose
WM831x ON-pin input driver. It reports the PMIC ON pin as `KEY_POWER`, using an interrupt for assertion and polling to detect deassertion.

## Important APIs/Data Structures
`struct wm831x_on` stores input device, delayed work, and parent `struct wm831x`. The driver reads `WM831X_ON_PIN_CONTROL` and tests `WM831X_ON_PIN_STS`.

## Control Flow
Probe gets the parent WM831x, maps the platform IRQ through `wm831x_irq()`, allocates state/input, initializes delayed work, requests a threaded rising IRQ, registers input, and stores state. IRQ schedules immediate polling. Poll reads ON status, reports `KEY_POWER` based on the active-low status, syncs input, and reschedules itself every 100 jiffies while the button remains pressed. Remove frees the IRQ and cancels work.

## Dependencies
Depends on WM831x MFD APIs, platform IRQ resource, input core, and workqueues.

## Integration Points
The PMIC parent supplies register access and IRQ mapping. Userspace receives power-key events from evdev.

## Risks
Remove calls `free_irq()` with the raw platform IRQ, while probe requested the mapped IRQ from `wm831x_irq()`, which is a potential mismatch depending on mapping semantics. Polling interval is fixed and may delay release events. Register read failures cause continued polling.

## Test/Build Signals
Build requires WM831x headers. Runtime validation is press interrupt scheduling, release detection by polling, clean remove without IRQ leak, and no stuck key after read errors.

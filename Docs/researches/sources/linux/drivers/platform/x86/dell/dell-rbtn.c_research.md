# Research: sources/linux/drivers/platform/x86/dell/dell-rbtn.c

## Purpose
`dell-rbtn.c` handles Dell Airplane Mode Switch ACPI devices (`DELRBTN`, `DELLABCE`). Depending on firmware-reported type, it exposes either an rfkill device for a hardware slider or an input hotkey device for a toggle button. It also exports notifier registration so other drivers can consume slider events.

## Important APIs/Data Structures
`enum rbtn_type` distinguishes unknown, toggle, and slider devices. `struct rbtn_data` stores type, rfkill pointer, input device pointer, and suspend state. ACPI methods `CRBT`, `GRBT`, and `ARBT` identify type, read state, and acquire/release the device. Exported APIs are `dell_rbtn_notifier_register()` and `dell_rbtn_notifier_unregister()`.

## Control Flow
Probe checks the ACPI type, allocates state, acquires the ACPI device, initializes input or rfkill according to type, and installs an ACPI notify handler. Notifications with event `0x80` produce either `KEY_RFKILL` input events or rfkill state updates plus atomic notifier calls. Suspend marks notifications to ignore; resume schedules delayed clearing of that flag to suppress unwanted firmware notifications.

## Dependencies
The driver depends on ACPI platform matching, rfkill, input, platform devices, PM sleep hooks, and atomic notifier chains.

## Integration Points
`dell-laptop.c` dynamically requests the exported notifier functions to receive radio switch events and may cause `dell-rbtn` to auto-remove its own rfkill devices while another module owns radio state. Userspace sees either `/sys/class/rfkill` or an input device named `DELL Wireless hotkeys`.

## Risks
Auto-removal of rfkill devices depends on notifier registration state and can affect userspace-visible devices. The ACPI state is inverted in `rbtn_get()` (`return !output`), so firmware semantics must remain understood. Resume notification suppression is timing-sensitive.

## Test/Build Signals
Build requires ACPI, INPUT, and RFKILL. Runtime tests should cover both toggle and slider ACPI return values, notifier register/unregister behavior, auto-remove toggling, resume notification suppression, and clean remove that calls `ARBT(false)`.

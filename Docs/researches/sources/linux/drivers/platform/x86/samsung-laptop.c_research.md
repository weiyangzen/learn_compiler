# Research: sources/linux/drivers/platform/x86/samsung-laptop.c

## Purpose
`samsung-laptop.c` supports older Samsung laptops whose controls are exposed through Samsung's BIOS/SMM SABI interface rather than standard ACPI. It provides backlight, rfkill, performance level, battery life extender/charge type, USB charging, lid handling, keyboard backlight LEDs, and debugfs access to raw SABI commands.

## Important APIs/Data Structures
`struct samsung_laptop` is the central state object, holding SABI mappings, platform/backlight/rfkill/LED/debugfs state, quirks, PM notifier, and battery hook. `struct sabi_config` describes SABI versions, memory header offsets, commands, supported performance levels, and brightness ranges. `struct sabi_data` is the command payload/result buffer.

## Control Flow
`samsung_init()` rejects EFI boot, checks DMI unless forced, allocates state, chooses whether to own backlight based on ACPI video policy, registers a platform device, maps the F0000 firmware segment, finds `SECLINUX` or `SwSmi@`, maps the SABI interface buffer, optionally enables Linux mode, probes the brightness stepping quirk, creates sysfs/backlight/rfkill/LED/lid/battery/debugfs integrations, and registers a PM notifier. Exit reverses all registrations and disables Linux/lid modes.

## Dependencies
The driver depends on DMI, raw IO/memory mapping, backlight, LED class, rfkill, power-supply battery hooks, ACPI video backlight arbitration, debugfs, PM notifiers, and non-EFI legacy firmware mapping.

## Integration Points
SABI commands back all subsystem integrations. Backlight users access a `samsung` backlight device. Wireless and Bluetooth appear as rfkill devices. Battery life extender is exposed both as deprecated sysfs and as a power-supply `CHARGE_TYPES` extension. Keyboard backlight is a LED class device. Debugfs `samsung-laptop/call` allows manual SABI command execution.

## Risks
The driver directly maps legacy firmware memory and triggers SMM through SABI, so wrong matches or `force=1` can be hazardous. It is disabled under EFI to avoid unsafe legacy assumptions. Many optional commands are detected by issuing firmware calls. Debugfs raw command access is powerful and can alter platform state. Brightness stepping quirks require runtime probing that changes brightness during init.

## Test/Build Signals
Build requires the selected subsystems and x86 firmware interfaces. Runtime evidence includes DMI match, detected SABI signature, platform device `samsung`, subsystem devices for supported features, debugfs population when enabled, and successful cleanup of Linux mode on module unload.

# Research: sources/linux/drivers/platform/x86/panasonic-laptop.c

## Purpose
`panasonic-laptop.c` supports Panasonic Let's Note ACPI hotkeys, vendor backlight control, mute/sticky-key/eco-mode attributes, and optional optical-drive power control. It binds to Panasonic ACPI HKEY devices and translates vendor firmware state into Linux input, backlight, and sysfs interfaces.

## Important APIs/Data Structures
`struct pcc_acpi` is the main state container, holding the ACPI handle, SINF data cache, input device, optional backlight, and cached settings restored after resume. `panasonic_keymap` maps HKEY codes to Linux keys. `SINF_BITS` indexes ACPI `SINF` package entries. The main firmware calls are `SQTY`, `SINF`, `SSET`, `HINF`, and `\_SB.ECWR`.

## Control Flow
Probe reads `SQTY`, allocates one extra SINF slot for firmware off-by-one cases, registers an input device, retrieves BIOS data, optionally registers a vendor backlight if ACPI video selected vendor backlight, resets sticky-key mode, creates sysfs attributes, installs an ACPI notify handler, optionally registers a `panasonic` platform device for `cdpower`, installs an i8042 filter, and returns. Notify event `0x80` calls `HINF`, extracts key code and press/release state, filters brightness keys if ACPI video handles them, and reports via sparse keymap. Resume rewrites cached firmware settings.

## Dependencies
The driver depends on ACPI, input sparse-keymap, backlight, i8042/serio filtering, platform devices, sysfs, and ACPI video backlight arbitration.

## Integration Points
It exposes hotkeys through the input subsystem, backlight through a `panasonic` backlight device, and vendor attributes directly on the ACPI device. Optional optical-drive power uses ACPI methods `\_SB.STAT`, `\_SB.FBAY`, `\_SB.CDDI`, and `\_SB.CDDR` plus an ACPI eject notifier.

## Risks
The firmware interface is model-dependent and validated mostly by SINF length. Several sysfs stores accept only broad numeric ranges and do not always surface ignored values as errors. The i8042 filter has static extended-byte state and suppresses duplicate volume keys globally while installed. Optical-drive ACPI paths are hard-coded.

## Test/Build Signals
Build requires ACPI, input, backlight, and i8042 support. Runtime evidence includes binding to `MAT0012`/`MAT0013`/`MAT0018`/`MAT0019`, a Panasonic input device, expected sysfs attributes based on `num_sifr`, optional vendor backlight, and correct hotkey reporting without duplicated PS/2 volume events.

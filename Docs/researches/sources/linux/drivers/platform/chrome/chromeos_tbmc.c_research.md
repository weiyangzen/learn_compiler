# Research: sources/linux/drivers/platform/chrome/chromeos_tbmc.c

## Purpose
This file implements the ChromeOS ACPI tablet-mode switch driver. It reports convertible tablet-mode state through the input subsystem by evaluating the firmware `TBMC` method.

## Important APIs/Data Structures
The driver binds to ACPI ID `GOOG0006`. `chromeos_tbmc_query_switch()` evaluates `TBMC` and reports `SW_TABLET_MODE`. `chromeos_tbmc_notify()` handles ACPI notifications, and `chromeos_tbmc_open()` reports current state when the input device is opened.

## Control Flow
Probe allocates and registers an input device, enables wakeup, and installs an ACPI notify handler. On ACPI event `0x80`, it queries tablet-mode state and reports it. Resume and input open also query and report state. Remove unregisters the notify handler and disables wakeup.

## Dependencies
The file depends on ACPI, input, platform devices, PM wakeup handling, and module infrastructure. Kconfig requires ACPI and INPUT.

## Integration Points
Firmware sends notifications from `GOOG0006` when EC host events indicate mode changes. User space observes `SW_TABLET_MODE` through the Linux input subsystem.

## Risks
Only event `0x80` is handled; unexpected firmware events are logged. If the `TBMC` method fails, the input state is not updated. Wakeup is enabled on the platform device, so notification behavior affects system wake decisions.

## Test/Build Signals
Build is controlled by `CONFIG_CHROMEOS_TBMC`. Runtime validation should cover ACPI binding, initial/open/resume state reads, event-driven state changes, and wakeup behavior.

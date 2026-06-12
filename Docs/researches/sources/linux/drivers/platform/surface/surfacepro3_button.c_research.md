# Research: sources/linux/drivers/platform/surface/surfacepro3_button.c

## Purpose
This driver provides power, home, and volume button input support for Surface Pro 3/4-era ACPI button devices that do not fit the standard SoC button-array model.

## Important APIs/data structures
The ACPI match table covers `MSHW0028` and `MSHW0040`. `struct surface_button` stores the input device, physical path string, and suspend state. Notify constants map ACPI event values to press/release events for power, home, volume up, and volume down. `surface_button_check_MSHW0040()` uses a DSM query for OEM Platform Revision to avoid binding to later devices that reuse `MSHW0040`.

## Control flow
Probe checks the ACPI bus ID is `VGBI`, filters `MSHW0040` devices through the DSM revision rule, allocates driver and input state, configures EV_KEY capabilities, registers the input device, enables wakeup, and installs an ACPI notify handler. The notify handler decodes event IDs, emits input key press/release events when not suspended, and calls `pm_wakeup_dev_event()` on button press during suspend. Suspend and resume only set the local suspended flag. Remove unregisters the ACPI notify handler, disables wakeup, unregisters input, and frees state.

## Dependencies
The file depends on ACPI platform-device binding, ACPI notify handlers, input core, PM wakeup helpers, DSM evaluation, and simple PM ops.

## Integration points
It binds as a platform driver using the ACPI match table. Its exported user-visible interface is a host-bus input device named `Surface Pro 3/4 Buttons`. It cooperates with system wakeup by using device wakeup state and `pm_wakeup_dev_event()`.

## Risks
The `MSHW0040` compatibility filter assumes nonzero OEM Platform Revision means a different device should own the hardware. During suspend, events wake the system but are not reported to input until resume, which is intentional but can surprise event tracing. Unsupported tablet-mode notifications are only warned once.

## Test/build signals
Build requires ACPI and input support. Runtime signals include successful input registration, ACPI notify handler installation, `dev_info` identifying the ACPI device, key events for expected notify values, wakeup behavior during suspend, and rate-limited logs for unknown events.

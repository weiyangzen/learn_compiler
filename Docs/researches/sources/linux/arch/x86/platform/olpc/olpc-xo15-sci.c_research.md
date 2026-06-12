# Research: sources/linux/arch/x86/platform/olpc/olpc-xo15-sci.c

## Purpose
This file implements XO-1.5 SCI handling through ACPI GPEs, mainly for EC event draining, battery/AC notification, and optional lid wake-on-close behavior.

## Important APIs/Data Structures
- `set_lid_wake_behavior()` invokes an ACPI control method to toggle wake-on-close behavior.
- `process_sci_queue()` drains OLPC EC SCI messages.
- `xo15_sci_gpe_handler()` schedules deferred SCI work from an ACPI GPE.
- `lid_wake_on_close` sysfs attribute exposes the user-tunable lid behavior.
- `xo15_sci_drv` is the ACPI driver binding to device ID `XO15EC`.

## Control Flow
- ACPI add callback fetches the GPE number via `_GPE`, installs the GPE handler, creates the sysfs attribute, flushes queued EC events, unmasks all SCI sources, enables the GPE, and enables device wakeup if valid.
- The GPE handler only schedules work; actual EC event processing happens in workqueue context.
- Resume reenables all EC events and refreshes power-supply state.
- Remove disables the GPE, removes the handler, cancels work, and removes the sysfs knob.

## Dependencies
- Depends on ACPI device/GPE infrastructure, OLPC EC commands, workqueues, and power_supply APIs.

## Integration Points
- Bridges ACPI-delivered XO-1.5 SCI events into the shared OLPC EC event model and generic Linux power-supply notification path.

## Risks
- If the custom ACPI method `\\_SB.PCI0.LID.LIDW` is absent or changes semantics, lid wake control degrades to warnings only.
- GPE setup failure prevents all SCI processing for this path.

## Test/Build Signals
- Built with `CONFIG_OLPC_XO15_SCI`.
- Probe log reports the chosen GPE number; sysfs attribute creation is a visible integration artifact.

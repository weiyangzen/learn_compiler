# Research: sources/linux/arch/x86/platform/olpc/olpc-xo1-sci.c

## Purpose
This file implements XO-1 System Control Interrupt handling, translating EC, power-button, RTC, ebook-mode, and lid events into Linux input, wakeup, and power-supply notifications.

## Important APIs/Data Structures
- Input devices `power_button_idev`, `ebook_switch_idev`, and `lid_switch_idev` represent user-visible event sources.
- `process_sci_queue()` drains EC SCI events and maps them to battery/AC/ebook actions.
- `xo1_sci_intr()` is the central interrupt handler for ACPI PM and GPIO-derived SCI events.
- Setup helpers initialize SCI routing, EC GPIO events, lid GPIO events, and input devices.
- Sysfs attribute `lid_wake_mode` controls whether lid wake happens on open, close, or always.

## Control Flow
- Probe validates OLPC hardware, records ACPI base I/O, creates input devices, configures lid and EC GPIO event routing, clears pending events, performs an initial state sync, installs the SCI IRQ, and finally unmasks all EC SCI sources.
- Interrupt handling acknowledges PM and GPE status, reports power-button and RTC wake events, schedules work to drain EC SCI messages, and refreshes lid state.
- Suspend adjusts which wake sources remain armed, including special lid inversion handling to catch the correct next edge.
- Resume reestablishes lid tracking, reenables all EC events, and refreshes battery/AC state.

## Dependencies
- Depends on CS5535 GPIO/PIC programming, OLPC EC commands, input and power_supply subsystems, suspend hooks, and XO-1 PM wake-mask helpers.

## Integration Points
- Uses `olpc_ec_cmd`/SCI query facilities from shared OLPC code.
- Reports state through input devices and wakeup events consumed by generic user-space stacks.
- Cooperates with the XO-1 RTC device and XO-1 PM wake-mask logic.

## Risks
- The lid logic relies on unusual Geode GPIO edge behavior and manual inversion; regressions here can silently lose wake events.
- SCI handling mixes hard IRQ acking with deferred EC queue draining; ordering mistakes can drop events.
- Multiple subsystems are coupled through global pointers and platform-global wakeup mask state.

## Test/Build Signals
- Built with `CONFIG_OLPC_XO1_SCI`.
- Runtime logs include SCI IRQ mapping, errors for setup failures, and debug SCI event traces when enabled.

# Research: sources/linux/drivers/acpi/acpica/evevent.c

## Purpose
`evevent.c` initializes and dispatches ACPI fixed events. It brings up fixed-event state before SCI enablement, installs SCI/global-lock interrupt infrastructure, detects active fixed events at interrupt time, clears status bits, calls registered handlers, and disables unhandled events to contain interrupt storms.

## Important APIs And Data Structures
- Initialization entry points: `acpi_ev_initialize_events()` and `acpi_ev_install_xrupt_handlers()`.
- Fixed-event helpers: internal `acpi_ev_fixed_event_initialize()` and `acpi_ev_fixed_event_dispatch()`.
- Interrupt-time scanners: `acpi_ev_fixed_event_detect()` and `acpi_any_fixed_event_status_set()`.
- Global structures used heavily here include `acpi_gbl_fixed_event_handlers[]`, `acpi_gbl_fixed_event_info[]`, `acpi_fixed_event_count[]`, `acpi_gbl_global_event_handler`, and `acpi_gbl_events_initialized`.

## Control Flow
`acpi_ev_initialize_events()` is the early init entry point. On hardware-reduced systems it returns immediately. Otherwise it initializes fixed events first and GPEs second so no SCI-triggered event can fire before the corresponding software structures and handlers exist.

`acpi_ev_install_xrupt_handlers()` is the later interrupt-hook stage. It installs the SCI handler, then the global-lock fixed-event handler, and finally marks global event infrastructure initialized.

`acpi_ev_fixed_event_initialize()` zeroes each fixed-event handler/context pair and disables every supported fixed event by writing to the enable bit register. This gives ACPICA a known baseline before any handlers are installed.

At interrupt time, `acpi_ev_fixed_event_detect()` reads PM1 status and enable registers, scans every defined fixed event, and only treats an event as active when both status and enable bits are set. For each active event it bumps the counter, optionally invokes the global event callback, and then calls `acpi_ev_fixed_event_dispatch()`.

`acpi_ev_fixed_event_dispatch()` clears the event status bit first, then either calls the installed per-event handler or, if none exists, disables the event and reports an error so repeated interrupts do not continue.

## Dependencies
- Low-level ACPI hardware register access routines from the hardware/event layers.
- GPE initialization from `evgpeinit.c`.
- SCI and global-lock handler installation from other event-manager modules.
- Fixed-event handler registration APIs elsewhere in ACPICA.

## Integration Points
- Called during ACPICA subsystem initialization before full event enablement.
- SCI interrupt dispatchers use `acpi_ev_fixed_event_detect()` to service fixed-event sources.
- Global event handlers and per-event handlers installed elsewhere are invoked from this file.
- Works alongside GPE logic, which is initialized in the same stage but handled in separate modules.

## Risks
- Fixed events are serviced in interrupt context, so ordering and minimal work are critical.
- Clearing status before invoking handlers avoids repeated interrupts but means handler failures cannot preserve the original edge/level indication.
- Missing handlers deliberately disable events, which is safe operationally but can hide platform functionality if registration ordering regresses.
- Hardware-reduced short-circuiting must stay consistent with other event modules to avoid partial initialization.

## Test/Build Signals
- Diagnostic signals include explicit initialization exceptions and error messages when fixed events lack handlers.
- Good tests cover hardware-reduced builds, successful SCI/global-lock installation, active fixed events with and without handlers, and PM1 register read failures.
- The whole file is gated out under `!ACPI_REDUCED_HARDWARE`, so reduced-hardware build matrices matter.

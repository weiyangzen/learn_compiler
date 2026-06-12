# Research: sources/linux/arch/s390/pci/pci_event.c

## Purpose
Handles asynchronous zPCI platform events, translating firmware error and availability notifications
into Linux PCI recovery, removal, and rescan actions.

## Important APIs/Data Structures
Important structures are the packed CCDF payloads `struct zpci_ccdf_err` and `struct
zpci_ccdf_avail`. Recovery is built around `zpci_event_attempt_error_recovery()`,
`zpci_event_do_error_state_clear()`, `zpci_event_do_reset()`, `__zpci_event_error()`,
`__zpci_event_availability()`, and the public entry points `zpci_event_error()` and
`zpci_event_availability()`.

## Control Flow
On error events the code looks up the current zPCI device by FID, refreshes the function handle,
gets the corresponding `pci_dev`, and either marks it permanently failed or runs the PCI error-
recovery callbacks in the expected sequence: `error_detected`, optional MMIO re-enable, optional
slot reset, and `resume`. Availability events switch on platform event codes to create devices, re-
scan configured functions, deconfigure existing devices, move functions into reserved state, or
perform broad rescan cleanup.

## Dependencies
Depends on generic PCI error-recovery APIs, SCLP and CLP support, zPCI bus helpers from `pci_bus.h`,
and status reporting through `pci_report.h`. It also touches virtualization-related fields such as
`kzdev` to detect pass-through devices that the host must not recover.

## Integration Points
This file is the asynchronous integration point between platform firmware and the rest of the Linux
PCI stack. It coordinates with drivers through `struct pci_error_handlers`, with bus management
through scan/remove helpers, and with operator reporting through `zpci_report_status()`.

## Risks
The biggest risks are stale-handle races, state transitions under `state_lock`, and partial recovery
when the driver does not implement or refuses the expected callbacks. Pass-through devices are
another sensitive case because host-side recovery is intentionally suppressed, which can leave the
device in permanent failure from the host’s point of view.

## Test/Build Signals
Build signals are the externally callable event entry points and the explicit adherence to the
documented PCI error-recovery sequence. Runtime validation comes from exercising recovery and
hotplug-like event paths; there are no dedicated tests in the file itself.

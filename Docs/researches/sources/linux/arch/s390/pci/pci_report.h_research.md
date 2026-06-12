# Research: sources/linux/arch/s390/pci/pci_report.h

## Purpose
Declares the public zPCI status-reporting hook used by other s390 PCI files when they need to send a
platform-visible operational report.

## Important APIs/Data Structures
The only API is `zpci_report_status(struct zpci_dev *zdev, const char *operation, const char
*status)`, with `struct zpci_dev` forward-declared to avoid pulling in broader zPCI internals.

## Control Flow
Control flow is entirely external: callers include this header and invoke the implementation in
`pci_report.c` when they want to report a state transition. The header itself contains no executable
logic.

## Dependencies
Depends only on a forward declaration of `struct zpci_dev`. That keeps compile-time coupling low and
makes the reporting interface easy to include from event-handling code.

## Integration Points
Its main integration point is `pci_event.c`, but any zPCI management path can include it without
dragging in PCI core headers. It therefore acts as a small architectural seam around a firmware-
reporting service.

## Risks
Risks are minimal and mostly contractual: callers must pass a valid `zdev` and strings whose meaning
is stable enough for operator reports. Because the header is so small, any signature drift would
quickly break all direct callers.

## Test/Build Signals
Build signals are simply successful inclusion and link resolution against `pci_report.c`. There are
no tests in the header itself.

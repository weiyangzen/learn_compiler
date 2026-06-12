# Research: sources/linux/arch/s390/pci/pci_report.c

## Purpose
Builds and submits human-readable PCI status reports to firmware through the SCLP error-notification
path, mainly for recovery and operational diagnostics.

## Important APIs/Data Structures
Important definitions are `struct zpci_report_error_data`, `struct zpci_report_error`, the private
debug dump formatter `debug_log_view`, and the exported routine `zpci_report_status()`. The helper
`zpci_state_str()` maps `pci_channel_state_t` values into stable textual labels.

## Control Flow
The function allocates one page, optionally resolves the current `pci_dev` and bound driver, formats
a short report plus a dump of the PCI debug log into the payload buffer, fills the SCLP error
header, timestamps the record, and submits it with `sclp_pci_report()`. Protected virtualization
guests short-circuit with `-ENODATA` because the platform would not consume the report.

## Dependencies
Depends on SCLP reporting support, the s390 debug buffer exported from `pci_debug.c`, and generic
PCI driver/device state. It also uses basic kernel formatting helpers and a fixed in-page payload
size budget.

## Integration Points
Integration is primarily with recovery paths such as `pci_event.c`, which use this file to turn
internal state transitions into platform-visible audit records. It also consumes the debug ring so
operator-facing reports carry recent message context rather than only a status code.

## Risks
The main risks are message truncation because the payload must fit into one page, report suppression
under protected virtualization, and the fact that `pci_get_slot()` may fail if the device is already
gone. Debug dump failure is logged but not fatal, so partial reports are possible by design.

## Test/Build Signals
Build signals are the public `zpci_report_status()` API and the SCLP call dependency. There are no
self-tests in the file; runtime validation is successful report submission and sensible payload
formatting during recovery flows.

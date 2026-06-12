# Research: sources/linux/net/nfc/nci/lib.c

## Purpose

`lib.c` provides shared NCI utility logic, currently the mapping from NCI status codes to Linux errno values.

## Important APIs and Data Structures

- `nci_to_errno()` converts `NCI_STATUS_*` values to standard negative errno codes.
- The function is exported for NCI core, transport, and driver users.

## Control Flow

The function switches on the status code. Success maps to `0`; known rejection, protocol, size, activation, transmission, timeout, and unknown-command conditions map to specific Linux errors. `NCI_STATUS_FAILED` and any unrecognized code map to `-ENOSYS`.

## Dependencies

The file depends on `<net/nfc/nci.h>` and `<net/nfc/nci_core.h>` for status definitions plus Linux errno/module headers.

## Integration Points

Response and notification handlers can use this conversion to expose NCI failures through kernel return codes and callbacks. The exported symbol is available to other NCI modules.

## Risks

The mapping is policy: changing an errno can alter userspace or driver error handling. Unknown statuses collapse to `-ENOSYS`, which may obscure whether the controller reported a transport, protocol, or vendor-specific failure.

## Test and Build Signals

Signals include successful symbol export, unit-style coverage of each known status mapping, and callers observing consistent errno values for command responses and data exchange failures.

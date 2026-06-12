# Research: sources/linux/drivers/misc/vmw_vmci/vmci_event.h

## Purpose
`vmci_event.h` declares the internal lifecycle and dispatch functions for the VMCI event subsystem.

## Important APIs/Data Structures
- `vmci_event_init()` initializes event subscriber lists.
- `vmci_event_exit()` tears down leftover event state.
- `vmci_event_dispatch()` accepts a VMCI datagram that carries event data and dispatches it to subscribers.

## Control Flow
The header establishes that events are initialized during module init, receive datagrams through the event dispatch entry point, and are torn down during module exit. Subscription APIs are provided by the public VMCI API header rather than this private header.

## Dependencies
It includes `<linux/vmw_vmci_api.h>` for event and datagram types. Implementations and callers depend on VMCI public event constants and datagram layouts.

## Integration Points
- `vmci_driver.c` calls init/exit.
- `vmci_datagram.c`, `vmci_guest.c`, `vmci_context.c`, and `vmci_queue_pair.c` call dispatch or generate event datagrams.
- Public exported subscribe/unsubscribe APIs are implemented in `vmci_event.c` but declared through VMCI API headers.

## Risks
- Since this header is minimal, changes to public event API declarations must be coordinated with `<linux/vmw_vmci_api.h>`.
- Event dispatch accepts generic datagrams; validation resides in implementation and must stay aligned with event payload definitions.

## Test/Build Signals
- VMCI module build confirms declaration compatibility.
- Runtime event tests should include module init/exit and dispatch of known event datagrams.

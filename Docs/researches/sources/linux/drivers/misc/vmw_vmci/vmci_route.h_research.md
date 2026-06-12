# Research: sources/linux/drivers/misc/vmw_vmci/vmci_route.h

## Purpose
`vmci_route.h` declares the VMCI route enum and the routing function shared by datagram and queue-pair code.

## Important APIs/Data Structures
- `enum vmci_route` has `VMCI_ROUTE_NONE`, `VMCI_ROUTE_AS_HOST`, and `VMCI_ROUTE_AS_GUEST`.
- `vmci_route()` takes mutable source handle, destination handle, a `from_guest` flag, and output route pointer.

## Control Flow
The header defines the contract that callers must pass a mutable source handle because route selection may fill in the source context when it is invalid. The implementation returns a VMCI status code and writes the selected route on success.

## Dependencies
It includes VMCI definitions for `struct vmci_handle` and status/ID constants. It otherwise avoids depending on host, guest, or context headers.

## Integration Points
- `vmci_datagram.c` uses the route result for datagram dispatch.
- `vmci_queue_pair.c` uses the route result to choose host or guest endpoint allocation.
- The implementation integrates with context and driver active-state APIs.

## Risks
- Callers that treat source handles as const will miss route side effects.
- Route enum additions require all switch/if users to handle the new route.
- The `from_guest` flag is security-sensitive because it affects whether hypervisor or host routes are allowed.

## Test/Build Signals
- Build catches signature mismatches in route users.
- Route behavior is best validated through datagram and queue-pair integration tests covering host, guest, and unified driver modes.

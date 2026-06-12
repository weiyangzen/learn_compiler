# Research: sources/linux/drivers/misc/vmw_vmci/vmci_route.c

## Purpose
`vmci_route.c` decides whether a VMCI datagram should be handled as host-local delivery or sent as a guest datagram to the hypervisor/device. It centralizes routing decisions based on source/destination handles, whether a message came from a guest, and which VMCI personalities are active.

## Important APIs/Data Structures
- `vmci_route()` mutates an invalid source context into the appropriate current/host context when allowed and returns `VMCI_ROUTE_AS_HOST`, `VMCI_ROUTE_AS_GUEST`, or an error.
- `enum vmci_route` is declared in the header and communicates the selected path.

## Control Flow
Routing first snapshots host and guest activity. It rejects invalid destination contexts. Hypervisor destinations require a guest device, cannot come from `from_guest`, cannot use host context as source, and route as guest.

Host-context destinations are routed as guest when a local client should send down to the host through a guest device, or as host when the datagram came from a guest or local host delivery is unambiguous. Hypervisor-sourced host events require host personality.

For non-host/non-hypervisor destinations, active host personality checks whether the destination CID exists locally. If it does, the message routes as host after filling an invalid source context and rejecting VM-to-VM delivery through the host. If no local context exists and no guest device is active, it returns unreachable. Otherwise the fallback is guest route, filling source context as needed.

## Dependencies
This file depends on VMCI definitions/API, `vmci_context.h` for context existence, `vmci_driver.h` for host/guest state and current CID, and `vmci_route.h`.

## Integration Points
- `vmci_datagram.c` calls `vmci_route()` before host or guest datagram dispatch.
- `vmci_queue_pair.c` uses route selection to choose guest or host queue-pair allocation path.
- `vmci_driver.c`, `vmci_host.c`, and `vmci_guest.c` provide the active-state and current-CID functions used here.

## Risks
- Route decisions intentionally account for unified host+guest driver ambiguity; small ordering changes can route local host traffic through the wrong personality.
- The function mutates `src->context` for invalid sources, so callers must pass a mutable source and expect side effects.
- `vmci_ctx_exists()` is used for routing but is inherently racy; later dispatch still needs robust context lookup/error handling.
- VM-to-VM restrictions are enforced in multiple places; route and dispatch policy must remain consistent.

## Test/Build Signals
- Tests should cover all combinations of host active, guest active, invalid/host/hypervisor/VM destination, `from_guest` true/false, invalid source context, and VM-to-VM attempts.
- Integration signals include datagram delivery to host endpoints, guest hypervisor messages, and host-to-VM context enqueue behavior.

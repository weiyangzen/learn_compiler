# Research: sources/linux/net/vmw_vsock/vmci_transport.h

## Purpose
`vmci_transport.h` defines VMCI-vsock transport protocol constants, control packet formats, per-socket transport state, notification state structures, and cross-file helper prototypes used by the VMCI transport and its notification implementations.

## Important APIs/Data Structures
- Protocol constants: `VMCI_TRANSPORT_PACKET_VERSION`, `VMCI_TRANSPORT_PACKET_RID`, `VMCI_TRANSPORT_HYPERVISOR_PACKET_RID`, `VSOCK_PROTO_PKT_ON_NOTIFY`, and `VSOCK_PROTO_ALL_SUPPORTED`.
- `enum vmci_transport_packet_type`: control packet types for request, negotiate, offer, attach, wrote/read notifications, reset, shutdown, waiting hints, and versioned request/negotiate.
- `struct vmci_transport_packet`: VMCI datagram payload for stream control messages, including source/destination ports, protocol bits, and a union for size, mode, handle, or waiting information.
- `struct vmci_transport_notify_pkt` and `struct vmci_transport_notify_pkt_q_state`: legacy and queue-state notification data.
- `union vmci_transport_notify`: selected notification state stored per socket.
- `struct vmci_transport`: VMCI per-socket transport state accessed through `vsk->trans`.
- Prototypes for sending WROTE, READ, WAITING_WRITE, and WAITING_READ notifications from normal and bottom-half contexts.

## Control Flow
The header itself has no executable control flow, but it defines the packet and state contract used by `vmci_transport.c` and notification helper files. Stream connection setup exchanges packet types from the enum, negotiates protocol bits, stores notify state in the union, and then uses the declared send helpers to signal read/write progress.

## Dependencies
The header depends on VMCI definitions and APIs from `linux/vmw_vmci_defs.h` and `linux/vmw_vmci_api.h`, plus `net/vsock_addr.h` and `net/af_vsock.h` for socket addresses and `struct vsock_sock`. It assumes notification ops types are declared by AF_VSOCK or related VMCI notification sources.

## Integration Points
`vmci_transport.c` uses all packet constants and `struct vmci_transport`. Notification implementation files use the declared send helpers and notification state layouts. The `vmci_trans(_vsk)` macro is the central cast from generic AF_VSOCK socket state to VMCI-specific state.

## Risks
Packet layout is part of the VMCI-vsock compatibility contract; changing fields, version, enum values, or resource IDs can break communication with existing VMware hosts/guests. The `vmci_trans()` macro assumes `vsk->trans` really points to `struct vmci_transport`, so transport assignment checks must prevent misuse. Notification state uses a union, making correct protocol selection mandatory before interpreting fields.

## Test/Build Signals
Build signals include successful compilation of `vmci_transport.c` and notification helper files against these declarations. Runtime signals include successful protocol negotiation, correct dispatch of all control packet types, read/write notification behavior under flow-control pressure, and compatibility with older peers using legacy packet notification.

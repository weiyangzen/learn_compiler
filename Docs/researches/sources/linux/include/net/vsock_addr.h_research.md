# Research: sources/linux/include/net/vsock_addr.h

## Purpose
This header declares helper routines for initializing, validating, comparing, unbinding, and casting AF_VSOCK socket addresses.

## Important APIs/Data Structures
- `vsock_addr_init()` initializes a `sockaddr_vm` with CID and port.
- `vsock_addr_validate()` validates a `sockaddr_vm`.
- `vsock_addr_bound()` reports whether an address is bound.
- `vsock_addr_unbind()` resets an address to an unbound state.
- `vsock_addr_equals_addr()` compares two VSOCK addresses.
- `vsock_addr_cast()` validates and casts a generic `sockaddr_unsized` plus length to `sockaddr_vm`.

## Control Flow
Callers initialize or cast addresses before bind/connect/listen operations. Validation gates reject malformed address families or lengths. Bound/unbind/equality helpers support socket lookup and state transitions.

## Dependencies
The header depends on `linux/socket.h`, VSOCK UAPI `sockaddr_vm`, and generic kernel socket address types.

## Integration Points
AF_VSOCK core, transports, bind tables, connect paths, and ioctl or getsockname/peername handlers use these declarations to keep address handling consistent.

## Risks
Incorrect validation can allow invalid CID/port combinations into lookup tables. Generic address casting must honor length exactly to avoid out-of-bounds reads. Unbound sentinel values must remain consistent across all VSOCK users.

## Test/Build Signals
Build signal is linkage with VSOCK address helper implementations. Runtime tests should cover valid/invalid family and length, wildcard/unbound CIDs and ports, equality, bind/unbind transitions, and casting from generic sockaddr storage.

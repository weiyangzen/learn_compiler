# Research: sources/linux/include/net/bluetooth/sco.h

## Purpose

This header defines the minimal socket ABI for Bluetooth SCO audio links. It provides the SCO default MTU, socket address layout, and socket option payloads used to query or configure SCO-specific connection properties.

## Important APIs/data structures

- `SCO_DEFAULT_MTU` sets the default SCO payload MTU to 500.
- `struct sockaddr_sco` contains the address family and destination/source `bdaddr_t` for SCO sockets.
- `SCO_OPTIONS` selects `struct sco_options`, currently only an `__u16 mtu`.
- `SCO_CONNINFO` selects `struct sco_conninfo`, carrying the HCI handle and three-byte device class.

## Control flow

The header does not implement behavior. SCO socket code is expected to use `sockaddr_sco` during bind/connect-style operations and handle `SCO_OPTIONS`/`SCO_CONNINFO` in socket option get/set paths. The MTU value influences packet sizing, while connection info reports controller-level connection metadata.

## Dependencies

The file relies on Bluetooth and kernel socket types supplied by includers: `bdaddr_t`, `sa_family_t`, `__u16`, and `__u8`. It has a normal include guard and no direct includes in this snapshot.

## Integration points

SCO protocol implementations and user-facing socket operations share these structures as ABI. HCI connection state feeds `sco_conninfo`, while socket setup uses the Bluetooth address in `sockaddr_sco`.

## Risks

Because the structures are socket ABI, changing field order or sizes can break user space. The header is intentionally small, so most correctness depends on callers validating address families, Bluetooth address values, MTU limits, and whether connection info is available for the current socket state.

## Test/build signals

Compile coverage verifies type availability. Runtime socket tests should cover creating SCO sockets, binding/connecting with `sockaddr_sco`, reading `SCO_OPTIONS`, and querying `SCO_CONNINFO` for an established connection. ABI tests should confirm structure sizes remain stable.

# Research: sources/linux/include/net/flow.h

## Purpose
Defines the generic routing flow keys used by IPv4 and IPv6 lookups. The header provides common metadata, protocol-specific address fields, transport identifier unions, and helpers for initializing or adapting flow objects.

## Important APIs/Data Structures
`struct flowi_common` carries shared route lookup inputs: output/input ifindex, L3 master device, mark, DSCP, scope, protocol, flags, security ID, UID, multipath hash, and tunnel key. `struct flowi4` and `struct flowi6` embed this common prefix and add IPv4 or IPv6 addresses plus `union flowi_uli` for ports, ICMP type/code, GRE key, and mobility header type. `struct flowi` is the generic union wrapper. `flowi4_init_output()`, `flowi4_update_output()`, and conversion helpers bridge protocol-specific and generic views.

## Control Flow
This header has no standalone runtime loop. The main flow is caller allocation or stack construction of `flowi4`/`flowi6`, initialization with lookup parameters, optional output update after an earlier lookup, and handoff to route/hash code. `flowi4_init_output()` normalizes TOS into `dscp_t`, forces input ifindex to loopback for output routes, clears tunnel/security/multipath fields, and records addresses and ports.

## Dependencies
Depends on IPv6 address definitions, atomics, `container_of`, kernel UID types, and `net/inet_dscp.h`. It forward-declares `struct flow_keys` for hash extraction.

## Integration Points
Used by IP routing, socket transmit paths, tunnel routing, multipath hashing, and flow dissector hash generation. The external `__get_hash_from_flowi6()` links IPv6 flow parameters to `struct flow_keys`.

## Risks
The common prefix macros rely on layout compatibility across `flowi_common`, `flowi4`, `flowi6`, and `flowi`. Incorrect initialization can leak stale flags, tunnel IDs, or ports into route decisions. DSCP and ECN must stay separated because `flowi4_init_output()` intentionally strips ECN bits.

## Test/Build Signals
Build coverage comes from IPv4/IPv6 routing and socket transmit compilation. Useful behavioral signals are route lookup tests with marks, UID rules, DSCP policy routing, GRE keys, tunnel IDs, and IPv6 multipath hash generation.

# Research: sources/linux/include/linux/drbd.h

## Purpose
This header defines public DRBD protocol/state constants shared between kernel and userspace-facing code.

## Important APIs/data structures
- Policy enums cover I/O error handling, fencing, disconnect behavior, after-split-brain behavior, no-data handling, congestion handling, read balancing, timeouts, notification types, peer states, and write ordering.
- `enum drbd_ret_code` defines stable administrative return codes and explicitly notes that new codes should be appended.
- Protocol and state enums define wire protocols A/B/C, roles, connection states, disk states, and state transition return values.
- `union drbd_state` packs role, peer role, connection state, disk states, suspension flags, and padding into a 32-bit value with endian-specific bitfield ordering.
- Constants define metadata flags, UUID indexes, magic values, metadata index values, shared-secret size, peer limits, and CPU mask size.

## Control flow
This header itself has no executable flow. DRBD configuration, netlink, and wire paths use these values to encode state, validate requests, return errors, and exchange metadata. `union drbd_state` is the compact state encoding passed across interfaces.

## Dependencies
For kernel builds it includes Linux/architecture integer and byte-order headers. For userspace-style inclusion it includes system types, wait/status, limits, and defines bitfield endian macros based on host byte order.

## Integration points
It integrates DRBD kernel internals, generic netlink schemas, management tools, metadata layout, and network packet compatibility. `drbd_genl.h` and `drbd_genl_api.h` rely on these constants for field defaults and enum meanings.

## Risks
The file is ABI-sensitive: changing enum order, return-code values, state bit widths, or magic constants can break userspace, metadata, or peers. Bitfield layout is explicitly endian-sensitive. Some comments identify legacy values and append-only constraints that must be preserved.

## Test/build signals
Build coverage comes from DRBD kernel and user-visible generated netlink code. Runtime signals include compatible admin return codes, correct state reporting across endian architectures, successful metadata recognition, and peer protocol negotiation within defined version bounds.

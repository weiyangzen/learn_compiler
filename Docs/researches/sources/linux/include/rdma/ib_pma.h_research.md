# Research: sources/linux/include/rdma/ib_pma.h

## Purpose
`ib_pma.h` defines Performance Management Agent MAD attribute IDs, capability flags, and wire payload structures for port samples and port counters.

## Important APIs/Data Structures
- Capability masks include all-port-select, extended width, non-IETF extended width, and transmit wait support.
- Attribute IDs cover class port info, port samples control/result, port counters, extended counters, and extended sample results.
- `struct ib_pma_mad` wraps a PMA MAD payload.
- `struct ib_pma_portsamplescontrol`, `ib_pma_portsamplesresult`, and `ib_pma_portsamplesresult_ext` model sampling control and result payloads.
- `struct ib_pma_portcounters` and `ib_pma_portcounters_ext` model standard and extended port counter payloads with select masks.

## Control Flow
Management code receives or constructs PMA MADs, selects attributes by ID, interprets the data area as the corresponding PMA structure, and uses select masks to choose which counters are queried or reset.

## Dependencies
The header depends on `rdma/ib_mad.h` for MAD headers, base management constants, and byte-order types.

## Integration Points
PMA definitions integrate with MAD agent traffic and driver/provider performance counter handling. They are used by subnet/performance management tools and kernel agents that answer PMA queries.

## Risks
The structures represent wire payloads, so packing, byte order, and reserved bit handling matter. Counter select masks differ between standard and extended counters. Some fields use only subsets of bits, making careless full-byte writes risky.

## Test/Build Signals
Build signals include PMA handlers compiling. Runtime signals include successful PMA GET/SET handling, accurate counter encoding, extended counter support only when advertised, and interoperability with management tools.

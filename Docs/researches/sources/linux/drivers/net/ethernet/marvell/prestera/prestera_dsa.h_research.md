# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_dsa.h

## Purpose

This header defines the public Prestera DSA tag contract. It fixes the tag length, command values, metadata container structures, and parser/builder function prototypes.

## Important APIs and Data Structures

- `PRESTERA_DSA_HLEN` defines the DSA tag length as 16 bytes.
- `enum prestera_dsa_cmd` defines the supported command values: `PRESTERA_DSA_CMD_TO_CPU` and `PRESTERA_DSA_CMD_FROM_CPU`.
- `struct prestera_dsa_vlan` carries VID, VPT, CFI, and tagged-state metadata.
- `struct prestera_dsa` carries VLAN metadata, hardware device number, port number, and CPU code.
- `prestera_dsa_parse()` and `prestera_dsa_build()` are the only exported functions.

## Control Flow

Callers allocate or provide a `struct prestera_dsa`, pass a 16-byte tag buffer to `prestera_dsa_parse()` on RX, then consume the decoded metadata. On TX, callers fill device and port fields in `struct prestera_dsa` and pass an output buffer to `prestera_dsa_build()`.

## Dependencies

The header only depends on `<linux/types.h>`. It is intentionally small and can be included by RX/TX code without pulling in broader driver internals.

## Integration Points

- Integrated with RX/TX packet processing through fixed-size DSA header parsing and construction.
- The decoded `cpu_code` integrates with devlink trap reporting.
- The decoded `hw_dev_num` and `port_num` integrate with Prestera port lookup by hardware identifiers.

## Risks

- All users must agree on the 16-byte header size. Any packet buffer manipulation that assumes a different tag length will corrupt Ethernet payload alignment.
- `struct prestera_dsa` has fields wide enough for decoded split fields, but the implementation still masks according to hardware layout.
- The enum comments describe only the two commands handled by this local implementation; unsupported command values are rejected by the parser.

## Test and Build Signals

- Build signal is successful inclusion from both parser implementation and packet-path code.
- RX/TX tests should verify callers reserve or strip exactly `PRESTERA_DSA_HLEN` bytes.
- ABI tests should verify that field sizes in `struct prestera_dsa` remain compatible with the bit masks used in `prestera_dsa.c`.

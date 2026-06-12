# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_ag_api.c

## Purpose

`lan966x_vcap_ag_api.c` is generated VCAP metadata for the LAN966x switch. It describes key fields, action fields, key/action field sets, typegroups, human-readable names, and top-level VCAP capabilities for IS1, IS2, and ES0 so the generic VCAP API can validate and encode rules for this hardware.

## Important APIs/Data Structures

- `static const struct vcap_field ..._keyfield[]` arrays define per-keyset field type, bit offset, and width.
- `static const struct vcap_field ..._actionfield[]` arrays define per-actionset field layout.
- `static const struct vcap_set ..._keyfield_set[]` and `..._actionfield_set[]` map VCAP field-set IDs to hardware widths, software widths, and type IDs.
- `..._set_map[]` arrays map field-set enums to the concrete field layout arrays.
- Typegroup arrays describe tag bits used to identify wide and narrow entries/actions.
- Name arrays map keyset, actionset, keyfield, and actionfield enums to strings for diagnostics.
- `const struct vcap_info lan966x_vcaps[]` exports the three hardware VCAP descriptions.
- `const struct vcap_statistics lan966x_vcap_stats` exports metadata counts and name tables.

## Control Flow

The file has no executable logic beyond static initialization. Control flow is data-driven in consumers: the VCAP API indexes `lan966x_vcaps[]`, selects a field set, looks up field offsets/widths, validates requested keys/actions, encodes rule cache words, and decodes diagnostics using the name arrays.

The generated data covers IS1 ingress classification keysets such as normal, IPv4/IPv6 tuple variants, double VLAN, router, and DMAC/VID; IS2 security/ACL keysets such as MAC, ARP, IPv4/IPv6, OAM, and SMAC/SIP; and ES0 egress VLAN keysets. Action fields likewise cover IS1 S1 actions, IS2 base and SMAC/SIP actions, and ES0 VID actions.

The top-level `lan966x_vcaps[]` entries state hardware capacities: IS1 has 192 rows and 4 subwords, IS2 has 64 rows and 4 subwords, and ES0 has 256 rows and 1 subword. They also expose action widths, sticky widths, default counter counts, and whether counter updates require counter-disable handling.

## Dependencies

- `lan966x_vcap_ag_api.h` for exported declarations.
- Generic VCAP definitions from `vcap_api.h`, including enum values for field IDs, field-set IDs, action IDs, action-set IDs, field types, and metadata structures.
- Linux `ARRAY_SIZE()` and type definitions through `<linux/kernel.h>` and `<linux/types.h>`.

## Integration Points

- TC flower offload uses this metadata indirectly through VCAP validation and rule encoding.
- PTP trap setup uses VCAP rule APIs that validate against these field/action descriptions.
- VCAP debugfs uses the name tables and VCAP info for readable output.
- The LAN966x VCAP implementation file uses register operations plus this metadata to map logical rules into hardware cache entries.

## Risks

- This file is generated; manual edits risk mismatch with the hardware, the VCAP API enums, or the generator.
- Enum ordering is critical. Array indexes such as `[VCAP_KF_*]` and `[VCAP_AFS_*]` must match `vcap_api.h`.
- Field offsets and widths are hardware contracts. A single incorrect width can corrupt adjacent keys/actions during encoding.
- Capacity metadata affects allocator decisions; incorrect row or subword counts can cause rule overlap or false `ENOSPC`.
- Consumers may reject valid TC rules or accept invalid ones if field-set maps omit or include the wrong fields.

## Test/Build Signals

- Build signal: generated indexes must compile cleanly against the current `vcap_api.h` enum set.
- VCAP unit or selftests should validate representative IS1, IS2, and ES0 rules and actionsets.
- `tc flower` tests should verify keys accepted by the driver are accepted by `vcap_val_rule()` and correctly installed.
- Debugfs/name tests should confirm readable names exist for fields/actions used in LAN966x rules.

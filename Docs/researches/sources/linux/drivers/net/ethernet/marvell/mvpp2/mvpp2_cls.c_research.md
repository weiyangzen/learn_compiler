# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.c

## Purpose
`mvpp2_cls.c` implements RSS and classifier support for the Marvell PPv2 driver. It programs classifier flow tables, lookup tables, C2 TCAM entries, per-port classifier defaults, ethtool RX hash options, ethtool classification/RFS rules, and RSS context indirection tables.

## Important APIs and Data Structures
- `cls_flows[]` maps parser result information to classifier flow ids, ethtool-like flow types, and supported Header Extracted Key (HEK) hash fields.
- Public classifier helpers include `mvpp2_cls_init()`, `mvpp2_cls_port_config()`, `mvpp2_cls_oversize_rxq_set()`, `mvpp2_cls_flow_read()`, `mvpp2_cls_lookup_read()`, `mvpp2_cls_c2_read()`, and hit-counter helpers.
- RSS APIs include `mvpp22_port_rss_init()`, enable/disable, context create/delete, indirection set/get, and ethtool RXFH get/set.
- RFS/ethtool classification APIs include `mvpp2_ethtool_cls_rule_get()`, `mvpp2_ethtool_cls_rule_ins()`, and `mvpp2_ethtool_cls_rule_del()`.
- Core data structures come from `mvpp2_cls.h` and `mvpp2.h`: `struct mvpp2_cls_flow`, `struct mvpp2_cls_flow_entry`, `struct mvpp2_cls_lookup_entry`, `struct mvpp2_cls_c2_entry`, `struct mvpp2_rfs_rule`, and `struct mvpp2_rss_table`.

## Control Flow
Classifier initialization enables the classifier, clears all flow-table entries, clears both ways of the lookup table, invalidates every C2 TCAM entry, bypasses the C2 FIFO stages, then initializes parser, lookup, and flow-table entries for each static `cls_flows[]` item.

Per-port configuration selects lookup way zero, creates a default lookup entry that routes to the port's first RX queue without classification engines, and installs a per-port C2 RSS/default-queue entry. RSS initialization creates a default global RSS table, maps the port's context 0 to it, fills it with default ethtool indirection, and configures default hash fields for IPv4, IPv6, TCP, and UDP flows.

Ettool RXFH set/get translates Linux `RXH_*` flags to HEK option bits and writes/reads the per-flow hash generation fields. Ettool classifier insertion creates a flow rule, validates action and match support, builds a C2 TCAM key/mask for VLAN and L4 ports, installs the C2 action, and adds matching flow-table entries. Deletion removes the port from flow-table entries and disables the matching C2 lookup.

## Dependencies
The file depends on MMIO accessors and state from `mvpp2.h`, classifier constants/prototypes from `mvpp2_cls.h`, and parser integration from `mvpp2_prs.h`. It also relies on Linux flow-rule, flow-action, ethtool RX flow, CPU topology, allocation, and networking helpers visible through included headers.

## Integration Points
- Parser integration occurs through `mvpp2_prs_add_flow()` and parser result-info fields embedded in `cls_flows[]`.
- Debugfs integration uses the public read/hit/accessor helpers to expose classifier state in `mvpp2_debugfs.c`.
- Ettool integration is represented by RXFH and RXNFC-style entry points that translate user-visible flow settings into hardware classifier/RSS programming.
- RSS uses the classifier C2 entry as the switch that enables RSS and selects a global RSS table via queue-number fields.
- Per-port state in `struct mvpp2_port` supplies port id, first RX queue, RX queue count, RSS context map, RFS rule storage, and netdev warning output.

## Risks
- `cls_flows[]` ordering is part of macro iteration behavior; entries with the same flow id must remain contiguous.
- C2 matching supports only a limited set of keys and a 64-bit TCAM key path in this implementation; unsupported dissector/action combinations return errors.
- RSS context deletion mutates classification rules while iterating associated RFS entries, so rule lifetime and array indexing must stay disciplined.
- Some paths replace existing RFS rules and must keep hardware, stored `rxnfc`, and `port->n_rfs_rules` synchronized on failures.
- HEK field count is capped at four fields, and fragmented-flow hash constraints are enforced by masking requested fields with `supported_hash_opts`.
- Queue and context encoding splits values into QHIGH/QLOW fields; invalid queue/context values would program incorrect hardware destinations.

## Test and Build Signals
- Build signals include successful compilation with `mvpp2_cls.h` prototypes and no missing parser/MMIO symbols.
- Runtime classifier signals include nonzero lookup/flow/C2 hit counters, expected default RX queue programming, and correct debugfs readings.
- Ettool tests should cover RXFH get/set for IPv4, IPv6, TCP, and UDP; RFS rule insert/get/delete; replacement at the same location; unsupported action rejection; RSS context create/delete; and indirection set/get.
- Traffic tests should validate that RSS spreads packets across configured RX queues and that drop/queue/RSS classification rules affect only matching flows.

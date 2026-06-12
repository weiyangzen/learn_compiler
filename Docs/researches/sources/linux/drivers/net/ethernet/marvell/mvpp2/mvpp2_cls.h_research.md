# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.h

## Purpose
`mvpp2_cls.h` declares the classifier and RSS contract for the PPv2 driver. It defines classifier table sizes, engine identifiers, HEK option bits, flow identifiers, C2 action encodings, flow-table indexing macros, classifier entry structures, iteration helpers, and public function prototypes implemented in `mvpp2_cls.c`.

## Important APIs and Data Structures
- Table constants define 512 flow-table entries, 64 lookup entries, 256 RX queues, 256 C2 TCAM entries, and four HEK fields per classifier flow.
- `enum mvpp2_cls_engine` names classifier engines, with this subset primarily using C2, C3HA, and C3HB.
- HEK option macros identify hash/match fields such as MAC DA, VLAN, VLAN priority, IPv4/IPv6 source/destination, and L4 source/destination ports.
- `enum mvpp2_cls_field_id` maps HEK options to hardware field ids used in flow-table entries.
- `struct mvpp2_cls_c2_entry`, `struct mvpp2_cls_flow_entry`, and `struct mvpp2_cls_lookup_entry` model the C2 TCAM/action/attribute entry, classifier flow table row, and lookup table row.
- `enum mvpp2_prs_flow` defines the classifier/parser flow ids used for tagged/untagged, fragmented/non-fragmented, IPv4/IPv6, TCP/UDP, IP, and non-IP traffic.
- Flow-table indexing macros derive C2 RFS entries, RSS entries, hash entries, and per-flow ranges from flow id, port, and rule location.
- Public prototypes expose RSS, RXFH, classifier initialization, debugfs read helpers, and ethtool classifier rule operations.

## Control Flow
This header shapes classifier control flow through indexing and iteration macros. `for_each_cls_flow_id*` macros assume the implementation's `cls_flows[]` array is grouped by flow id so initialization and hash-option updates can operate once per logical classifier flow. The C2/RSS/RFS index macros determine where `mvpp2_cls.c` writes hardware table entries for default RSS, per-port hash extraction, and user steering rules.

## Dependencies
The header includes `mvpp2.h` for global PPv2 structures and register context, and `mvpp2_prs.h` for parser result-info types used by `struct mvpp2_cls_flow`. It uses Linux bit macros and ethtool/flow types transitively through those headers.

## Integration Points
- `mvpp2_cls.c` is the direct implementation of all public prototypes and uses nearly every constant and macro in this header.
- `mvpp2_debugfs.c` uses the C2, flow-table, lookup, and flow getter APIs to expose classifier state.
- `mvpp2.h` provides `struct mvpp2_port`, `struct mvpp2`, RSS table storage, and RFS rule storage required by these APIs.
- Parser integration is encoded by `enum mvpp2_prs_flow` and `struct mvpp2_cls_flow` parser result-info fields.

## Risks
- Index macros encode hardware table layout; a wrong table-size constant or formula can cause overlapping classifier entries.
- The iterator macros rely on an external `cls_flows` symbol name and contiguous grouping, making them sensitive to implementation changes.
- HEK option bits and hardware field ids must remain consistent with the hardware extraction order expected by C2 TCAM key construction.
- `MVPP2_CLS_FLT_C2_RFS()` uses port and rule-location arithmetic that must stay within the per-flow entry range.
- Flow constants are shared among parser, classifier, RSS, and debugfs code, so renumbering affects multiple subsystems.

## Test and Build Signals
- Build signals include successful compilation of `mvpp2_cls.c` and `mvpp2_debugfs.c` against the declared prototypes and structures.
- Static tests should validate index formulas against table sizes and maximum ports/rule counts.
- Runtime signals include valid debugfs classifier directory contents, correct ethtool RSS hash-option reporting, and successful RFS rule insertion within `MVPP2_N_RFS_ENTRIES_PER_FLOW`.

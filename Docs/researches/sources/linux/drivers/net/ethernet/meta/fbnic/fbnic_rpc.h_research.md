# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_rpc.h

## Purpose

This header defines the receive parser/classifier model used by FBNIC RPC code. It provides TCAM state constants, table dimensions, MAC/IP/action TCAM data structures, RSS flow identifiers, reserved action and MACDA index layout, action TCAM field masks, and public RPC/RSS/filter helper prototypes.

## Important APIs/Data Structures

- TCAM states `FBNIC_TCAM_S_DISABLED`, `VALID`, `ADD/UPDATE`, and `DELETE` encode pending and committed hardware state.
- `struct fbnic_mac_addr` stores MAC mask/value pairs, state, and an action-TCAM owner bitmap.
- `struct fbnic_ip_addr` stores IPv4/IPv6 values in `in6_addr` form, version, state, and action ownership.
- `struct fbnic_act_tcam` stores action TCAM mask/value words, state, RSS enable mask, and destination action.
- RSS enums define host and xcast flow classes and flow hash option slots.
- Constants reserve BMC, NFC, and RSS action-table regions and MACDA regions for BMC, broadcast, multicast, host unicast, and promiscuous entries.

## Control Flow

The header encodes the state transitions used by `fbnic_rpc.c`: disabled entries are added, written entries become valid, valid entries can be updated or deleted, and delete entries are cleared back to disabled. Inline helpers `__fbnic_uc_unsync()` and `__fbnic_mc_unsync()` are wrappers around generic MAC owner-bit removal with fixed host TCAM owner IDs.

## Dependencies

It includes IPv6 UAPI types and Linux bitfield helpers, and references Ethernet address sizes. It forward-declares `struct fbnic_dev` and `struct fbnic_net` so RPC helpers can be shared without including the full device or netdev definitions.

## Integration Points

- `fbnic_netdev.c` relies on MAC sync, promiscuous, RSS, and TCAM write prototypes.
- `fbnic_pci.c` uses BMC RPC checks and reset helpers during service and firmware recovery.
- `fbnic_netdev.h` embeds RSS tables, key, and flow hash arrays sized by constants from this header.
- Etthool and timestamp paths indirectly use `fbnic_flow_hash_2_rss_en_mask()` and RSS reinit helpers.

## Risks

- Table dimension constants must match hardware CSR table sizes. Incorrect sizes can under-program or overrun hardware tables.
- Reserved offsets are part of the host/BMC contract; changing them without changing firmware expectations can break management traffic.
- Owner bit positions double as action table indices for host rules. Misusing these values can leave stale TCAM references.
- The inline unsync helpers depend on `__fbnic_xc_unsync()` semantics in the implementation file.

## Test/Build Signals

- Compile-time usage across netdev and RPC code should catch renamed constants or changed helper signatures.
- Static review should verify all arrays indexed by these constants have matching sizes in `struct fbnic_dev` and `struct fbnic_net`.
- Runtime validation should include BMC-present and BMC-absent filtering, RSS flow classes, and host multicast/unicast add-delete cycles.

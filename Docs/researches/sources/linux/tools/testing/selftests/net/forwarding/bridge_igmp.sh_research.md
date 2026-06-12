# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_igmp.sh

## Purpose

`bridge_igmp.sh` tests Linux bridge IGMP snooping behavior. It covers IGMPv2 report/leave handling, IGMPv3 include/exclude source filtering transitions, automatic S,G entries derived from *,G exclude entries, multicast forwarding behavior, source timers, and per-VLAN snooping interaction with STP state changes.

## Important APIs and Data Structures

- `ALL_TESTS` lists IGMPv2, IGMPv3 transition, timeout, auto-add, and per-VLAN STP tests.
- Multicast constants include `TEST_GROUP`, `TEST_GROUP_MAC`, `ALL_GROUP`, and `ALL_MAC`.
- `MZPKT_*` constants are raw IGMPv3 report payloads injected by mausezahn.
- Setup helpers are `h1_create()`, `h2_create()`, `switch_create()`, `setup_prepare()`, and `cleanup()`.
- IGMPv3 helpers are `v3include_prepare()`, `v3exclude_prepare()`, and `v3cleanup()`.
- Validation uses library helpers such as `brmcast_check_sg_entries`, `brmcast_check_sg_state`, `brmcast_check_sg_fwding`, and `mcast_packet_test`.

## Control Flow

Setup creates two hosts connected to bridge `br0` through two switch ports, enables multicast snooping and bridge querier mode, and initializes VRFs. The IGMPv2 test joins a group through `ip address ... autojoin`, waits for MDB creation, validates multicast forwarding, leaves the group, and validates MDB removal and blocked forwarding. IGMPv3 tests switch the bridge to IGMP version 3, inject crafted IGMP records, inspect `bridge -j -d -s mdb` JSON for filter modes and source lists, and validate forwarding for allowed or blocked sources.

Timeout and block tests adjust bridge multicast timer attributes before injecting reports. The automatic S,G test verifies that traffic from another port creates an `added_by_star_ex` S,G entry for a *,G exclude port. The per-VLAN tests enable VLAN multicast snooping/statistics, change either port or VLAN STP state, and check that IGMP query transmit counters increase after forwarding state is restored.

## Dependencies

The script depends on forwarding `lib.sh`, `ip`, `bridge`, `jq`, mausezahn via `$MZ`, tc availability because `CHECK_TC=yes`, bridge multicast snooping and querier support, MDB JSON detail output, VRF helpers, and multicast helper functions supplied by the forwarding library.

## Integration Points

It integrates with Linux bridge multicast snooping, MDB management, IGMPv2/IGMPv3 parser state machines, per-VLAN multicast contexts, bridge STP state, and bridge multicast statistics. It is wired into the forwarding harness through `ALL_TESTS`, `NUM_NETIFS`, `setup_wait`, `tests_run`, and `EXIT_STATUS`.

## Risks

Many assertions are timing-sensitive and use fixed sleeps after joins, leaves, and report injections. Raw IGMP payload constants must remain correct for the expected checksum and source-list semantics. JSON parsing assumes stable MDB field names such as `source_list`, `filter_mode`, `src`, and `flags`. Multicast counters can be affected by timer granularity or slow virtual environments.

## Test and Build Signals

Passing signals include MDB entries appearing and disappearing for IGMPv2, correct IGMPv3 filter mode and source-list state after each transition, expected source-specific forwarding decisions, timeout conversion from exclude to include, `added_by_star_ex` flags on auto-added S,G entries, and increased IGMP query transmit counters after STP state becomes forwarding.

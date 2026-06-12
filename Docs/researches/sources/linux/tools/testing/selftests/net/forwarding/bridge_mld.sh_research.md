# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_mld.sh

## Purpose
This selftest validates Linux bridge MLDv2 snooping behavior, especially include/exclude filter-mode transitions, source-specific group entries, automatic `S,G` creation from `*,G` exclude state, timeout handling, and per-VLAN snooping interaction with STP states.

## Important APIs and Data Structures
The file defines raw MLDv2 packets (`MZPKT_IS_INC`, `MZPKT_ALLOW`, `MZPKT_IS_EXC`, `MZPKT_TO_EXC`, `MZPKT_BLOCK`, and variants) and uses `TEST_GROUP=ff02::cc`. Helper functions `mldv2include_prepare`, `mldv2exclude_prepare`, and `mldv2cleanup` establish and remove MDB state. Assertions use `bridge -j -d -s mdb show`, `jq`, and library helpers `brmcast_check_sg_entries`, `brmcast_check_sg_state`, and `brmcast_check_sg_fwding`.

## Control Flow
Setup creates two IPv6 hosts behind `br0`, enables multicast snooping, MLDv2, a querier, and short query timings. Tests inject one or more crafted MLDv2 reports from host interfaces, sleep for state propagation or timeout, inspect the MDB source list and filter mode, and verify forwarding for accepted versus blocked source addresses. The final STP tests enable VLAN filtering and per-VLAN snooping, force port or VLAN state transitions, and check MLD query counters increase only after forwarding resumes.

## Dependencies
It sources `lib.sh` and requires `mausezahn`, `jq`, `bridge` JSON MDB output, multicast xstats, IPv6 bridge snooping, and `tc` support.

## Integration Points
This file exercises bridge multicast snooping state machines and integrates with forwarding helpers that validate actual source-specific delivery.

## Risks
Raw packet constants are brittle: checksum, link-local source, or MLD format changes can invalidate tests. Timer-heavy behavior can be flaky on overloaded hosts. Some tests depend on detailed MDB JSON fields.

## Test/Build Signals
Passing indicates correct MLDv2 state transitions, source-list accounting, forwarding decisions, automatic `S,G` handling, and per-VLAN/STP query behavior.

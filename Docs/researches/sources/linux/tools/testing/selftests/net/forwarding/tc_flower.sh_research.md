# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_flower.sh

## Purpose
This selftest validates a wide range of tc flower match keys. It covers Ethernet MACs, IP addresses and flags, VLAN/PCP, TOS/TTL, input device, MPLS fields, and ERSPAN options.

## Important APIs/Data Structures
`ALL_TESTS` enumerates all match-specific tests. The topology uses two interfaces with H2 ingress clsact. Each test installs one or more flower filters with handles, sends crafted packets using mausezahn or tunnel/MPLS helpers, and validates counters through `tc_common.sh`.

## Control Flow
Setup initializes H1/H2 and H2 clsact. Each match test adds wrong and correct filters, sends a packet with controlled headers, checks that only the expected handle is hit, then deletes filters. At the end the script optionally reruns with `tcflags="skip_sw"` when offload is available.

## Dependencies
It sources `tc_common.sh` and `lib.sh`. It requires `tc flower`, mausezahn, MPLS/tunnel-related packet crafting support for later tests, and optional hardware offload support.

## Integration Points
The file is the central classifier key integration test for flower. It links packet header construction to kernel classifier parsing and per-filter accounting across L2, L3, VLAN, MPLS, and tunnel metadata fields.

## Risks
Header crafting must exactly match flower key interpretation, especially MPLS stack entries and ERSPAN options. Some match keys may not be supported by all kernels or offload drivers. Exact packet counters can be sensitive to extra traffic on the test interface.

## Test/Build Signals
Signals are per-match `log_test` results and counter assertions. Runtime status is kselftest `EXIT_STATUS`; there is no build step.

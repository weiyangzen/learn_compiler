# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_connect.sh

## Purpose
`mptcp_connect.sh` is the main end-to-end MPTCP connectivity test harness. It builds a four-namespace routed topology, injects loss/delay/reordering, runs file transfers across many address/protocol combinations, and verifies data integrity plus MPTCP statistics.

## Important APIs/Data Structures
- Namespaces `ns1` through `ns4` form a multi-hop IPv4/IPv6 topology.
- Options configure tc delay/loss/reorder, ethtool offloads, IPv4-only mode, capture, file size, buffers, I/O mode, TCP fallback coverage, and MPTCP checksum.
- `do_transfer` runs paired `mptcp_connect` server/client processes, enforces timeout, checks transfer files, and validates MPTCP counters.
- `run_tests_lo`, `run_tests`, `run_tests_peekmode`, `run_tests_mptfo`, `run_test_transparent`, and `run_tests_disconnect` cover scenario groups.

## Control Flow
The script parses options, initializes namespaces and veth links/routes, optionally enables MPTCP checksums, configures offloads and netem, generates random input files, validates baseline pings, then runs loopback, multihost, peek, MPTFO, transparent proxy, and full disconnect test groups. It prints TAP summaries and exits with accumulated status.

## Dependencies
It depends on `mptcp_lib.sh`, generated `mptcp_connect`, `ip`, `tc`, `ethtool`, optional `tcpdump`, optional `nft`, MPTCP sysctls/counters, and network namespace privileges.

## Integration Points
Mode wrapper scripts invoke this file with specific options (`-C`, `-m mmap`, `-m sendfile`, `-m splice`). `mptcp/Makefile` lists it as a test program.

## Risks
Randomized loss, reordering, offload toggles, and file sizes broaden coverage but can make failures harder to reproduce. Counter expectations are sensitive to retransmissions, syncookies, and fallback behavior. Long-running background processes require reliable cleanup.

## Test/Build Signals
Success produces TAP pass results for ping and transfer groups and exits zero. On failure it prints namespace stats, capture logs when enabled, and preserves per-group failure status.

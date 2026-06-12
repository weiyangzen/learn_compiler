# Research: sources/linux/tools/testing/selftests/net/test_vxlan_nh.sh

## Purpose

`test_vxlan_nh.sh` validates VXLAN forwarding database entries that point to FDB nexthop groups. It covers basic transmit accounting, VXLAN learning interactions, and proxy ARP/IPv6 neighbor-discovery paths to ensure nexthop-backed VXLAN FDB entries work and do not crash the kernel in control paths that refresh or consult FDB entries.

## Important APIs/Data Structures

- `TESTS` lists five scenarios: IPv4 TX, IPv6 TX, learning, IPv4 proxy, and IPv6 proxy.
- `run_cmd` is the local command wrapper with optional verbose output.
- `nh_stats_get` reads nexthop group packet counters with `ip -s -j nexthop show id 10` and `jq`.
- `tc_stats_get` delegates to `tc_rule_handle_stats_get` from `lib.sh` for egress filter packet counters.
- Kernel-facing APIs include `ip nexthop add ... fdb`, `ip nexthop add ... group ... fdb`, `bridge fdb add ... nhid`, VXLAN device options such as `learning`, `proxy`, and `localbypass`, and userspace packet generators `mausezahn`, `arping`, and `ndisc6`.

## Control Flow

After option parsing and dependency checks, the script verifies that the installed `ip` command exposes nexthop statistics. It then creates a fresh namespace for each selected test, runs the test function, and cleans all namespaces.

`basic_tx_common` creates a dummy underlay route, attaches a tc flower filter for VXLAN UDP packets, programs a single-member FDB nexthop group, attaches a VXLAN FDB entry to that group, sends one Ethernet frame with `mausezahn`, and waits until both nexthop and tc packet counters increment.

`learning` sets up two local VXLAN devices with different local addresses and ports. It sends a frame that can cause a learning refresh of an FDB entry backed by a nexthop group; the pass condition is that the command path completes without a crash. `proxy_common` configures a VXLAN neighbor entry and an FDB entry using `nhid 10`, then sends ARP or NDISC traffic to exercise proxy reply suppression with nexthop-backed remote resolution.

## Dependencies

The script sources `lib.sh` for namespace setup, busywait helpers, `check_err`, `log_test`, and tc stats parsing. It requires root-capable namespace networking, `mausezahn`, `arping`, `ndisc6`, `jq`, VXLAN support, FDB nexthop support, and iproute2 support for nexthop stats.

## Integration Points

This is a targeted kselftest for the interaction between VXLAN FDB entries and the generic nexthop infrastructure. It exercises netlink programming through `ip` and `bridge`, FDB nexthop stats, tc egress observations, VXLAN learning, and VXLAN proxy neighbor handling for both IPv4 and IPv6 address families.

## Risks

Several tests are crash/regression sentinels rather than strict packet-output validators. The learning and proxy cases do not assert detailed datapath counters, so they mainly detect command failures or kernel faults. Counter-based TX tests depend on the availability and semantics of nexthop group stats in iproute2 and the kernel. Missing userspace packet tools cause the test to skip or fail before reaching kernel behavior.

## Test/Build Signals

Pass/fail is logged through `log_test` and `check_err` from the selftest library. `basic_tx_common` waits for both nexthop and tc counters to reach `1`. The file is a shell script with no compile step, but it expects the sibling `tfo`-style helper conventions from net selftests and a current networking stack.

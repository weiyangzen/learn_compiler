# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_ets_core.sh

## Purpose
This shared core builds the topology and control APIs for ETS qdisc tests. It provides VLAN-tagged traffic streams, bridge wiring, ETS qdisc installation in priomap or classifier mode, and the common setup/runner used by driver scripts.

## Important APIs/Data Structures
It defines `NUM_NETIFS=4`, `CHECK_TC=yes`, `PARENT`, `QDISC_DEV`, and callback-like functions such as `ets_start_traffic`, `ets_change_qdisc`, and `ets_delete_qdisc`. Helpers `sip` and `dip` map traffic class indexes to IPs. The topology uses VLANs 10, 11, and 12, bridges `br10`-`br12`, and an ETS qdisc with bands selected by priomap or basic filters.

## Control Flow
Driver scripts source this core after setting `lib_dir`. Setup creates host VLAN interfaces, switch VLAN interfaces, per-VLAN bridges, and a driver-provided bottleneck switch configuration. `priomap_mode` or `classifier_mode` selects the qdisc programming implementation. `ets_run` calls `tests_run`, and `ets_change_qdisc` dispatches into the selected mode.

## Dependencies
It sources `$lib_dir/lib.sh` and `$lib_dir/sch_ets_tests.sh`. It requires `tc`, VLAN devices, bridge devices, traffic generation helpers, MTU helpers, defer cleanup support, and ETS qdisc support.

## Integration Points
The core is the main integration layer between generic ETS behavioral checks and concrete topology drivers. It exposes callbacks consumed by `sch_ets_tests.sh` and requires drivers to implement `switch_create` and `collect_stats`.

## Risks
Callback name coupling is implicit and can break silently if drivers or tests change. The classifier path installs basic filters only on initial qdisc add, so qdisc lifecycle tracking through `QDISC_DEV` must stay correct. Scheduling assertions need a real bottleneck provided externally.

## Test/Build Signals
`ping_ipv4` checks basic VLAN reachability, while `ets_run` delegates behavioral results to the shared tests. No compilation is involved; sourced scripts determine final kselftest status.

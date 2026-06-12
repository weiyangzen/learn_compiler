# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_ets.sh

## Purpose
This driver script runs the ETS qdisc test suite over a veth/software-style forwarding topology. It validates strict priority, mixed strict/DWRR, DWRR, and plug behavior in both priomap and classifier modes.

## Important APIs/Data Structures
It sets `lib_dir=.` and sources `sch_ets_core.sh`. `ALL_TESTS` selects `ping_ipv4`, mode changes, and ETS behavioral tests. The local `switch_create` callback installs a TBF root qdisc on `$swp2` to create overcommitment, and `collect_stats` provides packet/byte accounting expected by `sch_ets_tests.sh`.

## Control Flow
The sourced core performs topology setup and calls this file's `switch_create` during switch construction. Test execution alternates between `priomap_mode` and `classifier_mode`, then invokes the shared ETS tests. The bandwidth bottleneck makes ETS scheduling observable at the receiver.

## Dependencies
It depends on `sch_ets_core.sh`, which in turn uses `lib.sh` and `sch_ets_tests.sh`. Runtime tools include `tc`, bridge/VLAN support, traffic generators from the forwarding library, and qdisc support for TBF and ETS.

## Integration Points
This file is the software backend for the generic ETS qdisc test framework. It integrates the abstract ETS tests with a concrete overcommitted datapath by installing a root TBF on the egress switch port.

## Risks
Rate and scheduling tests are sensitive to timing, CPU load, and TBF accuracy. If the artificial bottleneck is not strong enough, ETS selection may not be exercised. As a driver, it relies on callbacks matching names expected by the sourced core.

## Test/Build Signals
Signals come from `ping_ipv4` and the ETS tests' `log_test`/`check_err` results. There is no build phase; the sourced core drives kselftest exit status.

# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_tbf_root.sh

## Purpose
This driver validates a root TBF qdisc shaping all traffic on the egress switch port. It uses the shared TBF core to confirm that both VLAN traffic streams are shaped to the configured rate.

## Important APIs/Data Structures
It defines `ALL_TESTS` with `ping_ipv4` and `tbf_test`, sources `sch_tbf_core.sh`, and implements `tbf_test_one` plus `tbf_test`. The root TBF is installed on `$swp2` with handle 108.

## Control Flow
After common topology setup, `tbf_test` installs a root TBF, then runs `do_tbf_test` for both VLANs. The same root shaper should constrain traffic regardless of VLAN class. Cleanup is deferred through the shared framework.

## Dependencies
It depends on `sch_tbf_core.sh`, `lib.sh`, `tc` TBF support, VLAN/bridge topology helpers, and traffic/counter measurement utilities.

## Integration Points
This file provides the simplest root-qdisc TBF integration case, complementing PRIO/ETS classful variants. It validates that the shared measurement core detects root shaping independent of class hierarchy.

## Risks
A single root shaper can serialize both streams, so concurrent traffic or prior test traffic could affect measurements. TBF burst behavior must settle before the counter interval, handled by the core's wait.

## Test/Build Signals
Signals are ping success and two TBF rate checks. The script has no compile phase and exits through `EXIT_STATUS`.

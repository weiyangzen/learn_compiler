# Research: sources/linux/tools/testing/selftests/net/forwarding/skbedit_priority.sh

## Purpose
This selftest validates the `skbedit priority` tc action on ingress and egress. It confirms that edited skb priorities select the expected PRIO qdisc classes on the egress switch port.

## Important APIs/Data Structures
`ALL_TESTS` contains `ping_ipv4`, `test_ingress`, and `test_egress`. The topology uses two hosts and two switch ports, clsact qdiscs on `$swp1` and `$swp2`, and a root PRIO qdisc on `$swp2`. `test_skbedit_priority_one` installs flower filters and checks class and action counters.

## Control Flow
Setup initializes endpoints, installs clsact and PRIO. Baseline ping verifies connectivity. Each ingress/egress test installs a flower rule with `action skbedit priority`, sends UDP traffic with mausezahn, waits for class counters to advance, checks action hit counters, then removes the filter.

## Dependencies
It sources `lib.sh` and requires `tc` flower, skbedit, PRIO qdisc support, mausezahn, and counter polling helpers.

## Integration Points
The file connects tc action metadata mutation to qdisc classification. It verifies that priority changes made at ingress or egress are visible to later qdisc enqueue decisions.

## Risks
Class counter mapping depends on PRIO class IDs and priority-to-band mapping. Hardware offload may not support skb priority editing consistently. Counter polling can fail if generated traffic is delayed or filtered elsewhere.

## Test/Build Signals
Signals are baseline ping success plus counter-based `log_test` results for each priority/class mapping. The script is shell-only.

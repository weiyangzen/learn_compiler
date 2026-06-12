# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/fib_offload.sh

## Purpose
Checks visible IPv6 unicast route offload indications on mlxsw for prefixes, multipath routes, nexthop sharing, replacement, and insertion rate.

## Important APIs and Data Structures
Defines topology helpers for two ToR-side hosts and two spine ports. `ipv6_offload_check` counts `offload` routes. Test bodies manipulate `ip -6 route` entries, multipath nexthops, metrics, and large batch files.

## Control Flow
Setup creates VRFs, host addresses, and two routed spine interfaces. Route tests add/append/replace/delete IPv6 routes and compare expected offload counts. The rate test builds 40K /64 routes with 16 nexthops, times batch insertion, waits for offload count, then deletes the batch.

## Dependencies
Uses `lib.sh`, `devlink_lib.sh`, `ip -6`, `ip -batch`, `grep offload`, `wc`, `bc`, and temporary batch files.

## Integration Points
Targets mlxsw route offload flag propagation and adjacency/nexthop group management under normal and scale conditions.

## Risks
The rate test has a typo-like `total=$((nums_nhs * num_rts))` expression in the source; if `nums_nhs` is unset it can compromise the wait target. Large route batches are time and resource intensive. Offload indication races are mitigated only by short sleeps.

## Test/Build Signals
Pass signals are expected counts of `offload` route lines and insertion under 60 seconds. Requires four interfaces and a device capable of many IPv6 offloads.

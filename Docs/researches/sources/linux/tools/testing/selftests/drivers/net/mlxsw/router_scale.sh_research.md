# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/router_scale.sh

## Purpose
Helper library for route scale tests that add many IPv4 /32 routes and wait for mlxsw offload flags.

## Important APIs and Data Structures
Exports `ROUTER_NUM_NETIFS=4`, topology helpers, `wait_for_routes`, `router_routes_create`, `router_test`, and `router_cleanup`. It creates H1/H2 with router ports `rp1/rp2` and batch files of `ip route add 193.x.y.z/32 dev $rp2` commands.

## Control Flow
A caller sets up the router, invokes `router_test route_count should_fail`, records the baseline offload count, adds routes via `ip -b`, then busy-waits until at least `route_count` new non-failed offloads appear. Cleanup deletes temporary batch files and topology.

## Dependencies
Depends on generic forwarding helpers, `ip -b`, `busywait`, `tc qdisc` on H2 ingress, `grep offload`, and shell-generated temporary files.

## Integration Points
Provides reusable mlxsw route resource scale coverage for harnesses that know expected route capacity.

## Risks
Route generation can create large files and long waits. `router_routes_destroy` removes only the batch file, not the added routes; callers may rely on teardown/reload outside this helper. Offload counting via grep can be affected by unrelated routes.

## Test/Build Signals
Signal is the busywait delta reaching the requested route count or matching expected failure. Library file, not standalone.

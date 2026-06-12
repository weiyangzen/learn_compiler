# Research: sources/linux/tools/testing/selftests/net/fib_nexthop_nongw.sh

## Purpose
`fib_nexthop_nongw.sh` validates source address selection and reachability for a route that uses a nexthop object without an explicit gateway address. It ensures a direct device-only nexthop can be used for route lookup and ping.

## Important APIs/data structures
The script uses two namespaces, `h1` and `h2`. `h1` has a dummy `eth0` with `192.168.0.1/24` and a veth `veth0`; `h2` owns `veth1` with `192.168.1.1/32` and a default route via `veth1`. In `h1`, nexthop ID 1 is created with `dev veth0`, and route `192.168.1.1 nhid 1` uses it.

## Control flow
After option parsing, `setup()` creates namespaces, the dummy address holder, the veth pair, the peer address/default route, the gateway-less nexthop, and the route using that nexthop. The test then runs `ip route get 192.168.1.1` and `ping -c1 192.168.1.1` from `h1`, logging both as expected successes. An EXIT trap cleans up both namespaces.

## Dependencies
Dependencies include `lib.sh`, `ip`, ping, namespace support, dummy and veth devices, and kernel nexthop object support for device-only nexthops.

## Integration points
This is a focused FIB nexthop object regression test. It exercises the public `ip nexthop add id 1 dev veth0` contract and observes both route lookup and real packet forwarding.

## Risks
ARP is not explicitly configured despite the comment mentioning same MAC/ARP off, so behavior depends on normal neighbor discovery over the veth pair. The test is IPv4-only and narrow by design.

## Test/build signals
Two OK lines indicate route lookup and ping succeeded. Any failure sets `ret=1`, and the script exits with that value after cleanup.

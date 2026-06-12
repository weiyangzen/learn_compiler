# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_mdb_port_down.sh

## Purpose
This selftest verifies that permanent MDB entries can be added to and removed from a bridge port while that port is administratively down, and that forwarding behavior follows the entry once the port comes back up.

## Important APIs and Data Structures
The only test is `add_del_to_port_down`. It uses `TEST_GROUP=239.10.10.10` and corresponding multicast MAC `01:00:5e:0a:0a:0a`. The topology has two hosts attached through `swp1` and `swp2` to `br0`, with multicast snooping and querier enabled. Key APIs are `ip link set`, `bridge mdb add|show|del`, `bridge link set ... mcast_flood off`, and `mcast_packet_test`.

## Control Flow
Setup creates host addresses and a bridge with `swp2` multicast flood disabled. The test takes `swp2` down, adds a permanent MDB entry to it, brings it up, and expects multicast traffic from `h1` to reach `h2`. It then takes the port down again, confirms the MDB entry persists, deletes it while down, brings the port up, and expects the multicast traffic to stop forwarding.

## Dependencies
The file sources `lib.sh` and depends on bridge multicast snooping, mausezahn-backed `mcast_packet_test`, and link wait helpers.

## Integration Points
It targets MDB lifecycle behavior under bridge port state transitions, a narrower path than the full MDB configuration suite.

## Risks
The script includes a fixed `sleep 10` to wait out bridge multicast grace behavior, so slow or unusual environments may still be timing-sensitive. Packet forwarding checks require functioning multicast traffic generation.

## Test/Build Signals
Passing means permanent MDB entries survive link down/up when expected and can be deleted while the bridge port is down without leaving stale forwarding state.

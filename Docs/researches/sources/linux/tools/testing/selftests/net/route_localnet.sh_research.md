# Research: sources/linux/tools/testing/selftests/net/route_localnet.sh

## Purpose

`route_localnet.sh` tests routing 127/8 addresses across a veth link when `route_localnet=1`, including ARP behavior with strict `arp_announce` and `arp_ignore` settings.

## Important APIs/Data Structures

- `PEER_NS` is a temporary peer namespace name.
- `setup()` creates a veth pair, enables `route_localnet`, deletes the default local 127/8 route from both namespaces, assigns 127.25.3.4/24 and 127.25.3.14/24, and flushes route caches.
- `cleanup()` deletes the veth, restores the local 127/8 route in the host namespace, and deletes the peer namespace.
- `run_arp_announce_test()` and `run_arp_ignore_test()` set ARP sysctls and ping over the veth.

## Control Flow

`run_all_tests()` runs the ARP announce case and then the ARP ignore case. Each case calls `setup`, adjusts one ARP sysctl in both namespaces, pings the peer 127/8 address via `veth0`, prints `ok` or `failed`, and calls `cleanup`.

## Dependencies

It depends on root privileges, `ip`, `sysctl`, `ping`, network namespaces, veth, and mutable local routing table entries.

## Integration Points

The test targets kernel IPv4 routing and ARP behavior for loopback-address routing over non-loopback interfaces. It manipulates host namespace local routes, so cleanup restoration is essential.

## Risks

The script does not accumulate a failing exit code; it prints `failed` but continues. Cleanup restores the host local route with a hardcoded command that assumes standard 127.0.0.1 route semantics. An interrupted run can temporarily disturb host loopback routing.

## Test/Build Signals

Human-readable output reports `run arp_announce test`, `run arp_ignore test`, and `ok` or `failed` for each ping. The script itself lacks explicit kselftest skip/pass/fail exit handling.

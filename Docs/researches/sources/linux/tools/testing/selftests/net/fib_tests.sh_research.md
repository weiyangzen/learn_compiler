# Research: sources/linux/tools/testing/selftests/net/fib_tests.sh

## Purpose

`fib_tests.sh` is a broad IPv4/IPv6 FIB selftest suite. It validates route behavior under device unregister, administrative down, carrier changes, nexthop validation, route notifications, suppress rules, route add/replace/delete semantics, address metric behavior, route metrics, IPv4 routes using IPv6 gateways, rp_filter, address deletion, mangle mark handling, broadcast neighbor lookups, IPv6 route garbage collection, and multipath listing/load balancing.

## Important APIs and Data Structures

- `TESTS` lists the default suite and maps short names such as `unregister`, `down`, `carrier`, `nexthop`, and `ipv6_rt` to concrete functions.
- Namespace helpers are `setup()`, `cleanup()`, `route_setup()`, `route_cleanup()`, `forwarding_setup()`, and `forwarding_cleanup()`.
- Shared assertion helpers are `log_test()`, `run_cmd()`, `check_expected()`, `check_route()`, `check_route6()`, `check_rt_num()`, and `check_rt_num_clean()`.
- Route construction helpers include `add_rt()`, `fib4_nexthop()`, `fib6_nexthop()`, `add_route()`, `add_route6()`, and initial-route helpers.
- Dependency checks include `socat_check()`, `iptables_check()`, `ip6tables_check()`, `ip_neigh_get_check()`, `mpath_dep_check()`, and `ip_mpath_balance_dep_check()`.

## Control Flow

The main flow installs a cleanup trap, parses options, checks root and `iproute2` `fibmatch` support, cleans any stale namespace state, and dispatches selected tests through a case statement. Many tests create a namespace with `dummy0` and then mutate the device or route table while using `ip route get fibmatch` to validate lookup results.

The early suites cover route removal or retention when devices are deleted, brought down, or lose carrier. Route tests set up controlled IPv4/IPv6 topologies and verify route add/replace rules, multipath syntax, metric output, DS field handling, and local route cache behavior. Forwarding-oriented tests create veth topologies and use ping, netcat/socat, iptables/ip6tables mangle rules, tc filters, or interface statistics to validate data-plane effects. Multipath balance tests install multiple nexthops and verify traffic distribution through counters.

## Dependencies

The script sources `lib.sh`. It requires root privileges, `iproute2` with `fibmatch`, network namespaces, dummy/veth devices, sysctl writes, `ping` or `ping6`, and standard text utilities. Some tests require `socat`, `iptables`, `ip6tables`, `ip neigh get`, `tc`, flower classifiers, and socket/traffic generation helpers. It also depends on kernel support for IPv6 forwarding, FIB notifications, IPv6 route GC tunables, and multipath hash controls.

## Integration Points

This file is a central kselftest net FIB regression test. It interacts with rtnetlink route APIs, rule suppression, sysctl knobs, netdevice lifecycle events, neighbor tables, netfilter mangle marks, tc ingress counters, and IPv4/IPv6 route lookup paths. Its notification and multipath tests provide integration coverage across route management, forwarding, and packet classification subsystems.

## Risks

The suite is long and environment-sensitive. Several tests depend on exact output formatting, kernel timing, route garbage collection behavior, and packet counters. Optional dependencies can reduce coverage or cause skips. Tests that alter sysctls, iptables, tc state, or namespace devices need reliable cleanup to avoid cross-test contamination. Multipath balance tests can be statistically fragile if packet generation or counter reads are delayed.

## Test and Build Signals

The script reports kselftest pass/fail counters and exits with `ret`. Early skips occur for missing root, missing `ip`, or old `iproute2` without `fibmatch`. Per-test dependency checks gate optional coverage. Strong signals are expected `ip route get fibmatch` return codes, matching route dump strings and route counts, successful packet forwarding or blocking according to configuration, correct tc/stat counter deltas, and clean namespace teardown.

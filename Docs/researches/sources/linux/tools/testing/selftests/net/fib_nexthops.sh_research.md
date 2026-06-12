# Research: sources/linux/tools/testing/selftests/net/fib_nexthops.sh

## Purpose

`fib_nexthops.sh` is a Linux networking selftest for IPv4 and IPv6 FIB behavior when routes use nexthop objects. It exercises single nexthops, nexthop groups, resilient nexthop groups, FDB nexthop groups, route compatibility mode, multipath selection, runtime link/address changes, and stress loops that repeatedly replace or delete nexthops.

## Important APIs and Data Structures

- Test selection variables split coverage into `IPV4_TESTS`, `IPV6_TESTS`, and `ALL_TESTS`, with `-t`, `-4`, and `-6` command-line filtering.
- Namespace and topology helpers are `setup()`, `cleanup()`, `create_ns()`, and `get_linklocal()`.
- Assertion helpers include `log_test()`, `run_cmd()`, `check_output()`, `check_nexthop()`, `check_nexthop_bucket()`, `check_route()`, `check_route6()`, `check_route_dev()`, `check_large_grp()`, and `check_large_res_grp()`.
- Support probes are `check_nexthop_fdb_support()` and `check_nexthop_res_support()`.
- Functional suites include `basic()`, `basic_res()`, `ipv4_fcnal()`, `ipv6_fcnal()`, group and resilient group tests, compatibility mode tests, FDB group tests, multipath selection tests, and torture loops.

## Control Flow

The main block parses options, verifies root privileges, verifies the `ip` command and kernel nexthop support, then runs each selected test by calling `setup`, the named test function, and `cleanup`. `setup()` creates three namespaces named through `setup_ns`: `me`, `peer`, and `remote`. It builds two links from `me` to `peer` plus a third link from `peer` to `remote`, configures IPv4/IPv6 addresses, and installs remote return routes.

Individual tests use `ip nexthop add|replace|del|flush`, route installation, link state changes, address deletion, and route lookup checks. The basic and functional tests validate expected success and failure return codes. Group tests validate weighted groups, replacement semantics, reference handling, route linkage, and cleanup. Resilient tests validate bucket listing, bucket lookup, bucket migration, timers, and balance. Runtime tests alter devices, neighbor state, routes, and sysctls after nexthop objects are installed.

## Dependencies

The script sources `lib.sh` for namespace helpers such as `setup_ns`. It depends on root privileges, `iproute2` with the `ip nexthop` command, kernel nexthop object support, veth devices, bridge/FDB nexthop support for FDB-specific tests, resilient nexthop support for resilient-specific tests, `timeout`, `awk`, `grep`, and standard shell utilities. It uses network namespace sysctls for forwarding, multipath neighbor use, and linkdown route behavior.

## Integration Points

This file integrates with the kselftest net suite as an executable shell test. It directly targets rtnetlink nexthop object APIs through `ip nexthop`, route lookup through `ip route get`, and bridge/FDB behavior through `bridge` when FDB nexthop groups are tested. It also interacts with kernel sysctls controlling FIB compatibility output and multipath behavior.

## Risks

The test is sensitive to exact `iproute2` output strings, return codes, and feature availability. Large and torture tests can be slow or noisy on constrained systems. Several behaviors depend on namespace cleanup and device reference release, so failures can leave temporary namespaces if cleanup is interrupted. Multipath and resilient bucket checks can be timing-sensitive when neighbors, idle timers, or device state are involved.

## Test and Build Signals

Pass/fail is reported through `log_test()` counters and the final exit status. Skip paths return kselftest skip code `4` for missing root, missing `ip`, old `iproute2`, missing kernel nexthop support, or unsupported feature subsets. Useful signals are zero failed tests, expected skips for unavailable FDB/resilient features, successful namespace cleanup, and stable bucket balance/count output in resilient tests.

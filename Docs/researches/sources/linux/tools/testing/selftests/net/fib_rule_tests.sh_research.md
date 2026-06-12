# Research: sources/linux/tools/testing/selftests/net/fib_rule_tests.sh

## Purpose

`fib_rule_tests.sh` validates IPv4 and IPv6 FIB rule API behavior. It checks rule matching and rejection for output interface, input interface, DS field/TOS, DSCP, fwmark, UID range, L4 ports, IP protocol, source and destination prefixes, source port ranges, suppress-prefix-length behavior, VRF interactions, and socket connect paths.

## Important APIs and Data Structures

- Global route-table constants are `RTABLE`, `RTABLE_PEER`, and `RTABLE_VRF`.
- Address and device constants define a dummy interface and gateway/source addresses for IPv4 and IPv6.
- Setup helpers are `setup()`, `cleanup()`, `setup_peer()`, `cleanup_peer()`, `setup_vrf()`, and `cleanup_vrf()`.
- Feature probing is centralized in `fib_check_iproute_support()`.
- IPv6 helpers include `fib_rule6_test_match_n_redirect()`, `fib_rule6_test_reject()`, `fib_rule6_test()`, `fib_rule6_vrf_test()`, and `fib_rule6_connect_test()`.
- IPv4 mirrors the IPv6 structure through `fib_rule4_test_match_n_redirect()`, `fib_rule4_test_reject()`, `fib_rule4_test()`, `fib_rule4_vrf_test()`, and `fib_rule4_connect_test()`.

## Control Flow

The script parses `-t`, checks for root and the `ip` tool, verifies the generated `nettest` program, creates a clean namespace with `dummy0`, and dispatches each selected test name through a case statement. The base tests install a default route in a custom table, add one rule at a time, and use `ip route get` with matching and non-matching lookup attributes to verify that traffic is or is not redirected to the custom table.

IPv4 and IPv6 tests share the same pattern: add rule, run positive lookup, run negative lookup, delete the rule by resolved preference, and log the result. Rejection helpers verify invalid DS field values. Connect tests create a peer namespace and veth pair, install routes in a peer table, then use `nettest` with UDP/TCP and socket TOS/DSCP settings to prove that connect-time route selection honors matching rules. VRF tests temporarily enslave `dummy0` to a VRF and rerun rule matching in that context.

## Dependencies

The script sources `lib.sh` for namespace management and `check_gen_prog`. It depends on root privileges, `iproute2`, dummy interfaces, veth, VRF support for VRF tests, and the generated `nettest` helper. Optional rule selectors are gated by probing `ip rule help` and `ip route get help`, including `uidrange`, `sport`, `dport`, `ipproto`, and `dscp`.

## Integration Points

This is a kselftest net test for the kernel FIB rules engine and rtnetlink rule interfaces. It also verifies user-space/kernel compatibility by probing whether `iproute2` can express and route-get-test newer rule selectors. The connect tests integrate with socket-level TOS/DSCP handling through `nettest`.

## Risks

The test relies on specific `ip route get` output containing `table <id>`, so output format changes can cause false failures. Optional selector coverage depends on both kernel and `iproute2` support. Rule deletion by preference assumes the `ip rule show` output can be parsed with `cut`. Connect tests depend on `nettest` build availability and can fail if namespace routing or veth setup is partially stale.

## Test and Build Signals

Success is indicated by the final test counters and exit status `0`. Missing root, missing `ip`, or missing `nettest` causes an early skip/failure through kselftest helpers. Per-selector skips are printed when `iproute2` lacks support. Meaningful pass signals are positive route lookups hitting the intended custom table, negative lookups avoiding it, invalid DS field additions failing, and UDP/TCP connect tests matching DS field and DSCP expectations.

# Research: sources/linux/tools/testing/selftests/net/unicast_extensions.sh

## Purpose
`unicast_extensions.sh` tests Linux IPv4 handling for historically reserved or special address ranges. It checks whether addresses in 0/8, 240/4, high 255.255 ranges, subnet-lowest addresses, 127/8, and class D ranges can be assigned, pinged, used by TCP, and routed according to expected kernel behavior.

## Important APIs/Data Structures
The script uses `lib.sh`, `nettest`, `setup_ns`, `cleanup_ns`, `segmenttest`, `route_test`, `_do_segmenttest`, `_do_route_test`, `show_result`, and an `expect_failure` flag to invert expected outcomes for forbidden ranges.

## Control Flow
It first verifies `nettest`, then executes direct segment tests over a veth pair and routing tests over a three-namespace gateway topology. Allowed tests expect success for 240/4, 0/8 nonzero addresses, some 255.255 ranges, and lowest subnet addresses. The `expect_failure=true` block checks that 0.0.0.0, 255.255.255.255, 127/8, and class D uses fail.

## Dependencies
Requires root privileges, network namespaces, veth, `ip`, `ping`, and generated `nettest`. It uses short `timeout 2` ping checks.

## Integration Points
This is a standalone selftests/net script using common namespace helpers and the `nettest` generated program for TCP connectivity checks.

## Risks
Expected behavior is policy-like and can intentionally change with kernel patches; comments note that expected results may be flipped for experiments. The script suppresses command output during test bodies, so diagnosis relies on rerunning with edits or shell tracing. Timeout-sensitive ping/nettest calls can be noisy on slow systems.

## Test/Build Signals
Each test prints `TEST: ... [ OK ]` or `[FAIL]`. Final exit status is `result`. Missing `nettest` is handled by `check_gen_prog`.

# Research: sources/linux/tools/testing/selftests/net/srv6_iptunnel_cache.sh

## Purpose

`srv6_iptunnel_cache.sh` verifies that SRv6 lwtunnel destination cache state is not shared incorrectly between forwarded input-path traffic and locally generated output-path traffic. It constructs a route policy where forwarded packets may resolve the SID through a special table, while local packets to the same SRv6 destination must hit a blackhole.

## Important APIs and Data Structures

The shell APIs are compact: `cleanup`, `check_prerequisites`, `setup`, and `test_cache_isolation`. Constants define the test SID and destination (`SID=fc00::100`, `DEST=cafe::1`) plus deterministic MAC addresses for static neighbor entries. The topology uses three namespaces: source, router, and destination.

The important kernel objects are an SRv6 encapsulation route for `DEST`, a table `100` route resolving `SID` via the destination namespace, a main-table blackhole route for `SID`, and an IPv6 rule matching `iif veth-r0` to lookup table `100`.

## Control Flow

Setup creates two veth pairs, assigns IPv6 addresses, enables forwarding on the router namespace, installs the SRv6 encap route and local `End.DT6` decap route, and configures static neighbors. The test pins both forwarded and local pings to CPU 0 with `taskset`, since the destination cache is per-CPU.

The first local ping from the router must fail with an empty cache because `SID` is blackholed for local lookups. A forwarded ping from the source namespace must succeed and can populate the input-path cache. A second local ping must still fail; if it succeeds, the output path reused an input-path cached destination and the test fails.

## Dependencies

The script depends on `lib.sh`, root privileges, `ip`, `ping`, `sysctl`, `taskset`, veth, IPv6 forwarding, SRv6 `encap seg6`, `End.DT6`, IPv6 rules, blackhole routes, and per-CPU dst cache behavior in the kernel.

## Integration Points

This is a targeted networking kselftest for SRv6 lwtunnel cache isolation. It integrates with policy routing, the SRv6 input/output paths, local and forwarded route lookup, and the common namespace helpers in `lib.sh`.

## Risks

The test intentionally treats broken topology as `SKIP`, so diagnosing a skip requires checking both the local blackhole behavior and the forwarded path. CPU affinity is central to the bug trigger; running without `taskset` or on a system with unusual CPU restrictions can hide the issue. Static neighbor setup reduces nondeterminism but makes MAC/address mismatches fatal to setup validity.

## Test and Build Signals

There is no build step. Runtime signals are skip messages for missing tools/root/topology failures, `PASS: output path dst_cache is independent`, `FAIL: output path used dst cached by input path`, and the returned kselftest status.

# Research: sources/linux/tools/testing/selftests/drivers/net/team/non_ether_header_ops.sh

## Purpose
This regression test reproduces a non-Ethernet `header_ops` stacking scenario involving GRE, bond, and team devices. It verifies that IPv6 address assignment and multicast traffic do not crash when header operations are inherited through the stack.

## Important APIs/data structures
The test topology is `g0` GRE over dummy `d0`, enslaved to bond `b0`, which is enslaved to team `t0`. It uses namespace `ns1` from `setup_ns` and the shared `cleanup_all_ns` trap.

## Control flow
The script creates `ns1`, adds and addresses dummy `d0`, creates GRE `g0`, bond `b0`, and team `t0`, links them in the GRE-to-bond-to-team stack, brings them up, assigns IPv6 `2001:db8:1::1/64` to `t0`, then sends repeated IPv6 all-nodes multicast pings through `t0`. It prints a PASS line if no crash or command failure aborts the test.

## Dependencies
It depends on `ip`, network namespaces, GRE, bonding, team support, IPv6, and shared `net/lib.sh`.

## Integration points
The script targets the kernel net_device `header_ops` path through stacked virtual devices and multicast/MLD-triggered header generation.

## Risks
The primary failure mode is a kernel crash, not a rich userspace assertion. The repeated pings ignore packet delivery failure because exercising the path matters more than successful multicast reachability.

## Test/build signals
Success prints `PASS: non-Ethernet header_ops stacking did not crash` and exits with `EXIT_STATUS`; namespace cleanup runs on exit.

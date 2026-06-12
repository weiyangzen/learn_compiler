# Research: sources/linux/tools/testing/selftests/net/gre_gso.sh

## Purpose
Checks GRE over IPv6 GSO/TSO behavior by copying a large random file through GRE tunnels using both IPv4 and IPv6 inner TCP traffic, first with TSO enabled and then with TSO disabled.

## Important APIs/data structures
Key functions are `setup`, `cleanup`, `get_linklocal`, `gre_create_tun`, `gre_gst_test_checks`, `gre6_gso_test`, and `gre_gso_test`. The test uses a temporary 2 MiB file, one namespace, a veth pair, GRE/IP6GRE tunnel `gre1`, `socat` TCP listeners, and `ethtool -K veth0 tso`.

## Control flow
Argument parsing selects tests and pause/verbose modes. `gre_gso_test` calls `gre6_gso_test`, which builds the namespace, derives link-local addresses, creates the tunnel, assigns inner IPv4 and IPv6 addresses, runs copy tests, and cleans up.

## Dependencies
The script sources `lib.sh` and requires root, `ip`, `socat`, `ss`, `ethtool`, `dd`, `timeout`, and namespace support.

## Integration points
It exercises tunnel device creation, TCP segmentation offload behavior, and userspace stream transfer through kernel GRE encapsulation paths.

## Risks
The listener readiness loop increments an undeclared `i` and has no explicit timeout. The `timeout 1 socat` copy can be flaky on slow hosts. Cleanup kills a background PID if present.

## Test/build signals
Each copy logs `[ OK ]` or `[FAIL]`. Final output reports tests passed and failed, and the script exits with `ret`.

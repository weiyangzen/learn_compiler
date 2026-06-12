# Research: sources/linux/tools/testing/selftests/net/nat6to4.sh

## Purpose
`nat6to4.sh` is a minimal smoke test for the `nat6to4.bpf.o` tc program. It verifies that the BPF object can be attached to a namespace loopback device and process a UDP IPv4 datagram path without immediate failure.

## Important APIs/Data Structures
The script uses one temporary namespace, loopback, a default route via `127.0.0.2`, `tc qdisc add ... ingress`, and `tc filter add ... bpf object-file nat6to4.bpf.o section schedcls/egress4/snat4 direct-action`. Traffic is generated with `socat` to a multicast UDP4 destination.

## Control Flow
The script creates the namespace, brings loopback up, adds a loopback default route, attaches the ingress qdisc and BPF filter, then runs a single `socat` UDP datagram command inside the namespace.

## Dependencies
It requires root privileges, `ip`, `tc`, `socat`, namespace support, loopback routing, and a prebuilt `nat6to4.bpf.o` in the working directory.

## Integration Points
It directly exercises the `schedcls/egress4/snat4` section from `nat6to4.bpf.c`. It is intended to be run from the selftest output directory where the object file exists.

## Risks
There is no cleanup trap, so failed or completed runs may leave the temporary namespace behind. The script does not inspect translated packets; it mainly catches load/attach/runtime crashes or command failures.

## Test/Build Signals
Exit status is the primary signal. Any failing `ip`, `tc`, or `socat` command terminates the script because no explicit recovery is present.

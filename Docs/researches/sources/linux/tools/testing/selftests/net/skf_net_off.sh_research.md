# Research: sources/linux/tools/testing/selftests/net/skf_net_off.sh

## Purpose
`skf_net_off.sh` sets up a private namespace and TAP interface for `skf_net_off`, then runs the binary in no-filter, filtered linear skb, and filtered fragmented skb modes.

## Important APIs and Data Structures
The namespace name is `NS="ns-$(mktemp -u XXXXXX)"`. `cleanup` deletes that namespace on exit. The TAP device is `tap1` with fixed MAC `02:00:00:00:00:01` and IPv6 peer addressing `fdab::1`/`fdab::2`.

## Control Flow
The script creates a namespace, traps cleanup, brings loopback up, creates and configures the TAP device, disables GRO with `ethtool -K`, disables IPv4 early demux, then runs `./skf_net_off -i tap1`, `./skf_net_off -i tap1 -f`, and `./skf_net_off -i tap1 -f -F` inside the namespace.

## Dependencies
It depends on root privileges, `ip`, `ethtool`, `sysctl`, TAP support, network namespaces, and the compiled `skf_net_off` binary.

## Integration Points
This wrapper supplies the exact device and sysctl conditions expected by `skf_net_off.c`, isolating the test from host networking.

## Risks
The cleanup function unconditionally deletes the namespace and may print an error if setup failed before namespace creation. The script has no `set -e`, so failures in setup can cascade into less clear binary failures.

## Test/Build Signals
The three mode labels followed by `skf_net_off` `OK` output are success signals. Setup failures or binary errors return nonzero from the failing command path.

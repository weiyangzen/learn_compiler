# Research: sources/linux/samples/bpf/lwt_len_hist.sh

## Purpose
Sets up a network namespace and veth pair, attaches the LWT length histogram BPF program to a route, generates netperf traffic, prints trace output and histogram, then cleans up.

## Important APIs/Data Structures
Uses variables `NS1`, `VETH0`, `VETH1`, `BPF_PROG`, and `TRACE_ROOT`, plus a `cleanup` function.

## Control Flow
The script cleans old state, creates namespace and veth devices, assigns addresses, starts netserver in the namespace, enables tracing, attaches BPF route encapsulation for the peer address, runs netperf, prints trace lines and `./lwt_len_hist` output, cleans up devices/maps/namespace, and disables tracing.

## Dependencies
Depends on bash, iproute2 with LWT BPF support, netperf/netserver, tracefs, bpffs pinned map path, root privileges, and `lwt_len_hist.bpf.o` plus `lwt_len_hist` user reader.

## Integration Points
Exercises `lwt_len_hist.bpf.c` and `lwt_len_hist_user.c` as a complete sample workflow.

## Risks
Cleanup is not installed as a trap, so failures can leave namespaces, veth devices, or pinned maps. `rm` of the pinned map may fail noisily when absent. It assumes the tc globals pin path.

## Test/Build Signals
A successful run prints netperf output, trace output without comments, and a length histogram, then removes namespace and devices.

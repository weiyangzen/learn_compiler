# Research: sources/linux/samples/bpf/sampleip_kern.c

## Purpose
Counts sampled instruction pointers from perf events in a BPF hash map.

## Important APIs/Data Structures
Defines `MAX_IPS`, hash map `ip_map` keyed by instruction pointer, and perf-event program `do_sample`.

## Control Flow
For each perf event sample, `do_sample` reads `PT_REGS_IP`, looks up the IP count, increments it if present, or inserts an initial count of one.

## Dependencies
Depends on perf-event BPF context, `bpf_perf_event_data`, BPF helpers, and enough hash capacity for sampled IPs.

## Integration Points
Loaded by `sampleip_user.c`, which attaches it to per-CPU software CPU-clock perf events and resolves kernel symbols.

## Risks
Map full conditions are not handled beyond ignored update failures. It samples both user and kernel IPs and leaves interpretation to userspace.

## Test/Build Signals
Successful build to `sampleip_kern.o` and increasing `ip_map` entries during sampling.

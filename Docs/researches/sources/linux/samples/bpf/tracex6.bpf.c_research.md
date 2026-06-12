# Research: sources/linux/samples/bpf/tracex6.bpf.c

## Purpose
- Tracing sample for perf event arrays that counts map operation probes and emits perf events to user space.

## Important APIs/Data Structures
- Maps include perf event array and counter maps used by the user harness.
- `bpf_prog1()` on `htab_map_get_next_key` updates counters for map iteration activity.
- `bpf_prog2()` on `bpf_map_copy_value` inspects the map argument and records/calls perf output paths.

## Control Flow
- Kernel map-operation probes run when the user program performs BPF map lookups or iterations.
- The programs update shared maps and may write events through the perf event array for CPU-specific validation.

## Dependencies
- Depends on kprobe support for internal BPF map helper symbols and perf event array maps.
- Requires BTF or compatible type visibility for `struct bpf_map` in the probe macro path.

## Integration Points
- Loaded by `tracex6_user.c`, which creates perf events, updates the perf-event-array map, and checks per-CPU delivery.
- Demonstrates BPF tracing of BPF map internals.

## Risks
- Internal kernel symbol names and argument layouts are not stable API.
- Perf event array setup must match online CPUs or output delivery checks can fail.

## Test/Build Signals
- Runtime signal is successful per-CPU perf event delivery and expected map counter changes in the user program.
- Build signal is verifier acceptance of kprobe programs and map definitions.

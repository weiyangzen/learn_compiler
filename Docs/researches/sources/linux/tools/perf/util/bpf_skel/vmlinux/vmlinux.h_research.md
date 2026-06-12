# Research: sources/linux/tools/perf/util/bpf_skel/vmlinux/vmlinux.h

## Purpose
Provides a compact hand-written vmlinux header containing only kernel types and fields needed by this perf BPF tool subset.

## Important APIs/data structures
Defines typedefs, `timespec64`, cgroup/task/lock structures, tracepoint raw structs, perf sample context structs, runqueue/slab/zone/pglist types, and softirq constants with `preserve_access_index` annotations.

## Control flow
No executable flow. The header supplies CO-RE type information for BPF compilation and relocation.

## Dependencies
Includes Linux UAPI headers for BPF, types, perf events, and booleans.

## Integration points
Included by all listed `.bpf.c` skeleton sources so they can build without a full generated vmlinux.h.

## Risks
Only required fields are modeled; missing or inaccurate fields break compilation or CO-RE relocation. Comments note that some definitions are included to match generated-vmlinux behavior.

## Test/build signals
BPF object compilation and libbpf CO-RE load success are the key signals. Feature-specific tests exercise the fields used by each program.

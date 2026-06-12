# Research: sources/linux/tools/bpf/bpftool/skeleton/pid_iter.h

## Purpose
`pid_iter.h` defines the binary record shared between the BPF PID iterator program and bpftool userspace code.

## Important APIs/Data Structures
The single structure is `struct pid_iter_entry` with object `id`, process `pid`, optional `bpf_cookie`, a `has_bpf_cookie` flag, and a fixed 16-byte command name.

## Control Flow
There is no executable control flow. The BPF iterator fills this structure and writes it to the seq file; `pids.c` reads a stream of exact structure-sized records.

## Dependencies
The header assumes BPF fixed-width integer types and `bool` are available from the including BPF/userspace context.

## Integration Points
Included by `pid_iter.bpf.c` and `pids.c`. It is the ABI boundary between generated skeleton output and bpftool PID reference aggregation.

## Risks
Changing field order, size, or alignment breaks the reader unless both sides are regenerated and updated together. The 16-byte command buffer matches Linux task comm conventions and truncates longer names.

## Test/Build Signals
Build failures reveal missing type definitions. Runtime validation is the absence of `invalid PID iterator output format` errors and correct PID/command annotations in bpftool object listings.

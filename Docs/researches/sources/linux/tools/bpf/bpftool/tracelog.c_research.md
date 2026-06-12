# Research: sources/linux/tools/bpf/bpftool/tracelog.c

## Purpose
`tracelog.c` implements bpftool trace log streaming. It reads tracefs `trace_pipe` and writes lines to stdout or as JSON strings.

## Important APIs/Data Structures
Important globals are `trace_pipe_fd` and `buff`, cleaned up by the signal handler. Helpers validate tracefs mount points with `statfs()`, search known mount locations and `/proc/mounts`, and optionally call `mount_tracefs()`.

## Control Flow
`do_tracelog()` starts a JSON array if requested, resolves the trace pipe path, opens it, installs handlers for SIGHUP/SIGINT/SIGTERM, and loops on `getline()`. Each line is printed directly or added as a JSON string. The signal handler closes resources, ends JSON output, and exits cleanly.

## Dependencies
The file depends on tracefs, `/proc/mounts`, Linux magic constants, bpftool mount helpers and global options such as `block_mount`, and JSON writer state from `main.h`.

## Integration Points
`prog.c` can route `bpftool prog tracelog` variants to this generic trace pipe reader. It is also a standalone bpftool command implementation in builds that expose it.

## Risks
The function blocks indefinitely on trace pipe reads until interrupted. Auto-mounting tracefs may be undesirable, so `block_mount` must be honored. JSON mode must finish the array in signal paths; non-signal read failures return `-1` after cleanup.

## Test/Build Signals
Build requires tracefs constants or the fallback define. Runtime signals include successful discovery of `/sys/kernel/tracing/trace_pipe` or `/sys/kernel/debug/tracing/trace_pipe`, line streaming, and clean termination on Ctrl-C.

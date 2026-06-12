# Research: sources/linux/tools/bpf/bpftool/skeleton/pid_iter.bpf.c

## Purpose
`pid_iter.bpf.c` is the BPF iterator program used by bpftool to discover which tasks hold file references to BPF programs, maps, links, or BTF objects.

## Important APIs/Data Structures
It defines a local `enum bpf_obj_type`, local CO-RE layouts for perf-event links, weak and strong kernel symbols for BPF file operations, and a volatile `obj_type` rodata selector. Output records use `struct pid_iter_entry` from `pid_iter.h`.

## Control Flow
The `iter/task_file` program receives each task/file pair. It picks the expected file-operations symbol for the requested object type, filters out unrelated files, reads the object ID from `file->private_data`, optionally extracts a BPF cookie for perf-event links, copies the task command, and writes one binary record to the iterator seq file.

## Dependencies
The BPF program depends on `vmlinux.h`, BPF helper/tracing/CO-RE headers, kernel BTF, and availability of BPF iterator infrastructure. It uses CO-RE reads to tolerate kernel structure layout changes.

## Integration Points
`pids.c` loads this skeleton, sets `obj_type`, reads the binary records, and builds the userspace hashmap used by bpftool displays.

## Risks
File operation symbol names and link internals are kernel-sensitive. Perf-event cookie extraction is gated by enum value existence but still relies on compatible layouts. The userspace reader assumes fixed record size and matching `pid_iter.h`.

## Test/Build Signals
Skeleton generation compiles this BPF C into `pid_iter.skel.h`. Runtime coverage requires kernels with task file iterators and BTF, plus processes holding BPF object fds.

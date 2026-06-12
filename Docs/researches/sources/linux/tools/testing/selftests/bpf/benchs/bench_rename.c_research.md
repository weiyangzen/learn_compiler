# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_rename.c

## Purpose
Measures overhead of different BPF attachment types around repeated `rename()` activity.

## Important APIs/data structures
A small `ctx` stores the `test_overhead` skeleton and temporary file paths/fds. Six `struct bench` objects register base, kprobe, kretprobe, raw tracepoint, fentry, and fexit variants.

## Control flow
Validation rejects consumers. Setup creates temporary files and optionally attaches a selected BPF program from the skeleton. The producer repeatedly renames files back and forth. Measurement reads the benchmark hit counter, and common hit/drop reporting is used.

## Dependencies
Uses `fcntl`/filesystem syscalls, `test_overhead.skel.h`, libbpf program attachment, and the common `bench.h` environment.

## Integration points
Names `rename-base`, `rename-kprobe`, `rename-kretprobe`, `rename-rawtp`, `rename-fentry`, and `rename-fexit` are consumed by `run_bench_rename.sh`.

## Risks
Filesystem type, temporary directory behavior, and permissions affect baseline rename cost. Attachment support varies by kernel and BTF availability. The benchmark is sensitive to exact syscall path and tracepoint names.

## Test/build signals
The runner script expects the final summary line from `sudo ./bench -w2 -d5 -a rename-*`. Build requires the overhead skeleton and successful attachment for non-base variants.

# Research: sources/linux/samples/bpf/map_perf_test.bpf.c

## Purpose
Defines BPF syscall probes that stress different BPF map types for performance measurement.

## Important APIs/Data Structures
Maps include hash, LRU hash, no-common-LRU hash, array-of-maps with inner LRU, percpu hash, no-prealloc hash/percpu hash, LPM trie, array, and lookup-focused LRU hash. Programs are attached to syscall entry points such as `getuid`, `geteuid`, `getgid`, `getegid`, `connect`, `gettid`, `getpgid`, and `getppid`.

## Control Flow
Each syscall probe performs repeated map operations: update/lookup/delete loops for hash variants, connect-driven LRU test case selection from IPv6 address magic fields, repeated LPM trie lookup, and repeated hash/array lookup loops.

## Dependencies
Depends on CO-RE `vmlinux.h`, BPF tracing macros, syscall kprobe/ksyscall attach support, user memory reads for connect arguments, and map helper support for nested maps and LPM tries.

## Integration Points
Driven by `map_perf_test_user.c`, which attaches all programs, populates maps, triggers syscalls, and prints events per second.

## Risks
The connect probe decodes test parameters from a deliberately invalid userspace sockaddr. Probe availability varies by architecture and kernel. Map sizes may be changed by userspace before load, so assumptions in loops must match.

## Test/Build Signals
Successful build to `map_perf_test.bpf.o` and attach of all syscall programs. Runtime should print throughput for selected map tests.

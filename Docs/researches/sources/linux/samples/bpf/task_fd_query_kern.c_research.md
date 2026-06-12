# Research: sources/linux/samples/bpf/task_fd_query_kern.c

## Purpose
Provides minimal kprobe and kretprobe programs used to test querying BPF attachment metadata for task file descriptors.

## Important APIs/Data Structures
Defines `bpf_prog1` in `SEC("kprobe/blk_mq_start_request")` and `bpf_prog2` in `SEC("kretprobe/__blk_account_io_done")`, both returning zero.

## Control Flow
No meaningful runtime logic; each probe fires and immediately returns.

## Dependencies
Depends on kprobe/kretprobe support, availability of the block-layer symbols, and BPF tracing program loading.

## Integration Points
Used with the task-fd-query userspace sample listed in the BPF Makefile, which attaches probes and queries fd metadata.

## Risks
Kernel symbol names may change or be unavailable depending on configuration. Because the programs do nothing, all behavioral validation must come from userspace querying and attachment success.

## Test/Build Signals
Successful compile to `task_fd_query_kern.o` and successful probe attachment/query from the corresponding user tool are the relevant signals.

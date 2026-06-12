# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_local_storage_create.c

## Purpose
Measures the rate at which BPF local storage is created for socket owners or task owners.

## Important APIs/data structures
`struct thread` owns per-producer socket fd arrays or pthread arrays. Global `storage_type` selects `BPF_MAP_TYPE_SK_STORAGE` or `BPF_MAP_TYPE_TASK_STORAGE`, and `batch_sz` controls creation batches. `bench_local_storage_create_argp` exposes `--batch-size` and `--storage-type`.

## Control flow
`setup()` opens and loads `bench_local_storage_create`, stores the benchmark pid in BSS, attaches either `socket_post_create` or `sched_process_fork`, then allocates per-producer batch buffers. Producers either create and close UDP IPv6 sockets or create and join short-lived pthreads. `measure()` drains BPF-side create counts, and final reporting prints create rate, total creates, and owner/BPF error counts.

## Dependencies
Uses libbpf skeleton attachment, pthreads, sockets, atomic helpers from the benchmark framework, and BPF map type constants.

## Integration points
Registered as `local-storage-create` for the common runner. The attached BPF hooks observe owner creation events caused by the producer workload.

## Risks
Socket and pthread creation failures are counted but can also skew throughput. High batch size and producer count may hit process, fd, pid, or scheduler limits. Task-storage mode depends on fork tracepoint availability and thread lifecycle timing.

## Test/build signals
Success is a summary line with `creates` throughput and total count. Nonzero owner errors or BPF `create_errs` are explicitly printed and should be treated as degraded benchmark validity.

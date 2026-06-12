# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_ringbufs.c

## Purpose
Compares BPF ring buffer and perf buffer throughput using libbpf consumers, custom consumers, sampled notifications, back-to-back triggering, overwrite mode, and producer-only mode.

## Important APIs/data structures
`args` controls back-to-back mode, batch count, sample rate, ring/perf buffer sizes, output API use, overwrite, and producer-only benchmarking. Context structs hold ringbuf/perfbuf skeletons, libbpf handles, custom mmap state, epoll fd, and event data. Four benchmarks are registered: `rb-libbpf`, `rb-custom`, `pb-libbpf`, and `pb-custom`.

## Control flow
Validation checks supported producer/consumer combinations. Setup opens skeletons, configures rodata, sets ringbuf map flags and size, creates libbpf or mmap/epoll consumers, and attaches BPF programs. Producers trigger batches with `getpgid` unless producer-only mode lets BPF count hits. Consumers poll ringbuf/perfbuf data, optionally trigger the next batch, count samples, and measurement drains hits and drops.

## Dependencies
Uses libbpf ring buffer and perf buffer APIs, Linux ring buffer/perf event headers, mmap, epoll, memory barriers, generated skeletons, and common hit/drop reporting.

## Integration points
`run_bench_ringbufs.sh` exercises these names with multiple argument combinations. BPF rodata fields must match the companion programs' expectations for batch count, output mode, wakeup size, and producer mode.

## Risks
Custom consumers copy libbpf/internal kernel layout assumptions and can break with ABI changes. Ringbuf size must be power-of-two compatible for masks. Sample rates greater than batch count are rejected for perfbuf, and unsupported mode combinations abort.

## Test/build signals
Successful summaries include hits and drops. Build depends on skeleton generation and headers for perf/ring buffer structures; runtime validity is shown by no polling, mmap, epoll, or attach failures.

# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_count.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/benchs/bench_count.c` provides baseline userspace counter benchmarks for global and per-producer atomic increments.

## Important APIs and Data Structures

Exported benchmark names: `count-global`, `count-local`.
Important local APIs include:
- `count_global_measure`
- `count_local_setup`
- `count_local_measure`

Descriptor fields observed here include `.name`.

## Control Flow

The generic benchmark runner parses this file's optional `argp`, calls `validate()`, runs `setup()` to open/load/attach BPF resources or allocate state, starts producer threads, periodically calls `measure()`, and finally invokes the selected progress/final report callbacks.

## Dependencies

It depends on `bench.h`, libbpf/BPF helper headers, generated skeleton headers referenced in the include list, and local includes "bench.h".

## Integration Points

The module integrates with `bench.c` by exporting `const struct bench` descriptors that are listed by the runner and selected by benchmark name.

## Risks

Risks include kernel feature availability, generated skeleton drift, BPF verifier rejection, map sizing mistakes, thread-count assumptions, and noisy timing when producers are not pinned or warmup is too short.

## Test and Build Signals

Build signals are successful skeleton generation and linkage into the `bench` binary. Runtime signals are nonzero measured hits/events, clean setup/attach, valid argument parsing, and stable final throughput output.

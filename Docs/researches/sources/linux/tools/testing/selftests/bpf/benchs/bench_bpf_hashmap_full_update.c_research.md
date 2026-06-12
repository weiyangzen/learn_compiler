# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_full_update.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_full_update.c` benchmarks repeatedly updating a full BPF hash map and reports update throughput from a BPF-side timing buffer.

## Important APIs and Data Structures

Exported benchmark names: `bpf-hashmap-full-update`.
Important local APIs include:
- `validate`
- `measure`
- `setup`
- `hashmap_report_final`

Descriptor fields observed here include `.name`.

## Control Flow

The generic benchmark runner parses this file's optional `argp`, calls `validate()`, runs `setup()` to open/load/attach BPF resources or allocate state, starts producer threads, periodically calls `measure()`, and finally invokes the selected progress/final report callbacks.

## Dependencies

It depends on `bench.h`, libbpf/BPF helper headers, generated skeleton headers referenced in the include list, and local includes "bench.h", "bpf_hashmap_full_update_bench.skel.h", "bpf_util.h".

## Integration Points

The module integrates with `bench.c` by exporting `const struct bench` descriptors that are listed by the runner and selected by benchmark name.

## Risks

Risks include kernel feature availability, generated skeleton drift, BPF verifier rejection, map sizing mistakes, thread-count assumptions, and noisy timing when producers are not pinned or warmup is too short.

## Test and Build Signals

Build signals are successful skeleton generation and linkage into the `bench` binary. Runtime signals are nonzero measured hits/events, clean setup/attach, valid argument parsing, and stable final throughput output.

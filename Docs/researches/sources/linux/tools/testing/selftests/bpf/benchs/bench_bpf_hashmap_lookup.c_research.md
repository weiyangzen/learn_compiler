# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_lookup.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_lookup.c` benchmarks BPF hash-map lookups for configurable key sizes, map flags, entry counts, and loop counts.

## Important APIs and Data Structures

Exported benchmark names: `bpf-hashmap-lookup`.
Important local APIs include:
- `parse_arg`
- `validate`
- `measure`
- `patch_key`
- `setup`
- `events_from_time`
- `compute_events`
- `hashmap_report_final`

Descriptor fields observed here include `.name`.

## Control Flow

The generic benchmark runner parses this file's optional `argp`, calls `validate()`, runs `setup()` to open/load/attach BPF resources or allocate state, starts producer threads, periodically calls `measure()`, and finally invokes the selected progress/final report callbacks.

## Dependencies

It depends on `bench.h`, libbpf/BPF helper headers, generated skeleton headers referenced in the include list, and local includes <sys/random.h>, <argp.h>, "bench.h", "bpf_hashmap_lookup.skel.h", "bpf_util.h".

## Integration Points

The module integrates with `bench.c` by exporting `const struct bench` descriptors that are listed by the runner and selected by benchmark name.

## Risks

Risks include kernel feature availability, generated skeleton drift, BPF verifier rejection, map sizing mistakes, thread-count assumptions, and noisy timing when producers are not pinned or warmup is too short.

## Test and Build Signals

Build signals are successful skeleton generation and linkage into the `bench` binary. Runtime signals are nonzero measured hits/events, clean setup/attach, valid argument parsing, and stable final throughput output.

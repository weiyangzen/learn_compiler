# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_bloom_filter_map.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/benchs/bench_bloom_filter_map.c` benchmarks BPF bloom filter map hit and false-hit behavior, optionally comparing bloom filters, hash maps, and arrays.

## Important APIs and Data Structures

Exported benchmark names: `bloom-lookup`, `bloom-update`, `bloom-false-positive`, `hashmap-without-bloom`, `hashmap-with-bloom`.
Important local APIs include:
- `parse_arg`
- `validate`
- `trigger_bpf_program`
- `populate_maps`
- `check_args`
- `bloom_lookup_setup`
- `bloom_update_setup`
- `false_positive_setup`
- `hashmap_with_bloom_setup`
- `hashmap_no_bloom_setup`
- `measure`

Descriptor fields observed here include `.name`.

## Control Flow

The generic benchmark runner parses this file's optional `argp`, calls `validate()`, runs `setup()` to open/load/attach BPF resources or allocate state, starts producer threads, periodically calls `measure()`, and finally invokes the selected progress/final report callbacks.

## Dependencies

It depends on `bench.h`, libbpf/BPF helper headers, generated skeleton headers referenced in the include list, and local includes <argp.h>, <linux/log2.h>, <pthread.h>, "bench.h", "bloom_filter_bench.skel.h", "bpf_util.h".

## Integration Points

The module integrates with `bench.c` by exporting `const struct bench` descriptors that are listed by the runner and selected by benchmark name.

## Risks

Risks include kernel feature availability, generated skeleton drift, BPF verifier rejection, map sizing mistakes, thread-count assumptions, and noisy timing when producers are not pinned or warmup is too short.

## Test and Build Signals

Build signals are successful skeleton generation and linkage into the `bench` binary. Runtime signals are nonzero measured hits/events, clean setup/attach, valid argument parsing, and stable final throughput output.

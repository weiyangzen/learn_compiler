# Research: sources/linux/tools/perf/util/bpf_skel/bperf_cgroup.h

## Purpose
Defines shared constants controlling cgroup bperf BPF program bounds.

## Important APIs/data structures
- `BPERF_CGROUP__MAX_LEVELS` caps cgroup ancestor traversal at 10.
- `BPERF_CGROUP__MAX_EVENTS` caps events per cgroup at 128.

## Control flow
There is no executable flow; the constants are consumed at BPF compile time and by userspace load tests.

## Dependencies
Included by `bperf_cgroup.bpf.c` and userspace cgroup counter setup.

## Integration points
`bpf_counter_cgroup.c` uses these limits to test verifier loadability and to size expectations for expanded cgroup events.

## Risks
Raising constants increases BPF program size and verifier complexity; lowering them disables larger workloads.

## Test/build signals
Debug builds call a max-events skeleton load test to detect verifier failures tied to these constants.

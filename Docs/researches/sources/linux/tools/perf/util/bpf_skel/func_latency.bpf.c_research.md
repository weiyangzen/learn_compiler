# Research: sources/linux/tools/perf/util/bpf_skel/func_latency.bpf.c

## Purpose
Measures latency between function entry/return or paired raw tracepoints and records histogram plus aggregate stats.

## Important APIs/data structures
- `functime` maps pid/tid to start timestamp.
- `cpu_filter` and `task_filter` restrict collection.
- `latency` is a per-CPU histogram array.
- BSS stats include `total`, `count`, `max`, and `min`; rodata controls bucket behavior and units.

## Control flow
Begin programs check `enabled` and filters, then store a timestamp keyed by current pid/tid. End programs look up and delete the timestamp, compute a delta, bucket it, and update aggregate stats.

## Dependencies
Attached by `bpf_ftrace.c` as kprobe/kretprobe or raw tracepoints, with map sizes and filters configured by userspace.

## Integration points
Userspace reads the histogram and stats for perf ftrace latency output.

## Risks
Nested same-thread events overwrite the start timestamp. Stats max/min updates are not atomic. Bucket/unit configuration must match userspace display logic.

## Test/build signals
Tests can attach to a stable function or tracepoint pair and verify nonzero counts, histogram buckets, and min/max/mean values.

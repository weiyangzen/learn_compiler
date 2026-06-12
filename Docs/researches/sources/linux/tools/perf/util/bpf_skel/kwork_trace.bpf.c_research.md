# Research: sources/linux/tools/perf/util/bpf_skel/kwork_trace.bpf.c

## Purpose
BPF program for `perf kwork` report-mode runtime and latency aggregation for IRQ, softirq, and workqueue events.

## Important APIs/data structures
- `perf_kwork_time` stores start timestamps by work key.
- `perf_kwork_report` stores count, total, max, and max interval timestamps.
- `perf_kwork_names` records human-readable IRQ/softirq/workqueue names.
- CPU and name filter maps gate collection.

## Control flow
Runtime programs record entry timestamps and update reports on exit. Latency programs use raise/activate events as starts and entry/execute-start events as ends. Helpers enforce filters, resolve names, delete consumed timestamps, and update max/total/count metrics.

## Dependencies
Uses tracepoint-specific raw context structs from `vmlinux.h` and user-configured autoload choices from `bpf_kwork.c`.

## Integration points
Userspace reads report/name maps and converts them into `perf_kwork` report objects.

## Risks
Fixed `KWORK_COUNT` can limit high-cardinality workloads. Name filtering only applies when a name is available. Missing start or exit tracepoints causes dropped intervals.

## Test/build signals
Tests should exercise IRQ, softirq runtime/latency, and workqueue runtime/latency with CPU and name filters.

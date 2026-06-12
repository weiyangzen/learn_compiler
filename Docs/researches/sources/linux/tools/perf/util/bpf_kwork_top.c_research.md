# Research: sources/linux/tools/perf/util/bpf_kwork_top.c

## Purpose
Implements BPF-backed `perf kwork top` live runtime accounting for IRQ, softirq, and scheduler task execution.

## Important APIs/data structures
- Userspace mirrors BPF `time_data`, `work_data`, `task_data`, `work_key`, and `task_key`.
- `struct kwork_class_bpf` enables BPF programs per class.
- Main APIs are `perf_kwork__top_prepare_bpf`, start/finish/read/cleanup helpers.

## Control flow
Prepare opens `kwork_top_bpf`, disables all programs, enables selected class programs, configures CPU filtering, loads, fills filters, and attaches. Start and finish store BPF timestamps and toggle `enabled`. Read iterates `kwork_top_works`, walks per-CPU runtime arrays, creates `kwork_work` entries, and optionally enriches them from `kwork_top_tasks`.

## Dependencies
Uses perf kwork infrastructure, libbpf, perf CPU maps, and generated `kwork_top.skel.h`.

## Integration points
Supplies work records to `kwork->add_work`, allowing top-mode display code to reuse normal kwork classes and work records.

## Risks
Struct layout comments require sync with `kwork_top.bpf.c`. Per-CPU array sizing relies on `libbpf_num_possible_cpus()`. `perf_kwork__top_read_bpf()` has early returns that skip freeing `data` on lookup/add errors.

## Test/build signals
Skeleton load/attach and filter map failures are reported. Runtime tests should verify CPU-filtered and unfiltered top output for each supported class.

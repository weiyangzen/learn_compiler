# Research: sources/linux/tools/perf/util/bpf_kwork.c

## Purpose
Implements BPF-backed `perf kwork` trace/report collection for IRQ, softirq, and workqueue runtime or latency reports.

## Important APIs/data structures
- Mirrors BPF `struct work_key` and `struct report_data` for map reads.
- `struct kwork_class_bpf` connects a perf kwork class to load-preparation and name-resolution hooks.
- Public functions prepare, start, finish, read, and cleanup the `kwork_trace_bpf` skeleton.

## Control flow
Prepare opens the skeleton, disables all programs, enables only programs required by selected classes and report mode, sets CPU/name filter rodata, loads, fills filter maps, and attaches. Start/finish record monotonic timestamps and toggle BPF `enabled`. Read iterates `perf_kwork_report`, resolves names from `perf_kwork_names`, and updates `kwork_work` runtime or latency fields.

## Dependencies
Depends on perf kwork classes and report callbacks, libbpf, perf CPU maps, generated `kwork_trace.skel.h`, and matching BPF-side `MAX_KWORKNAME`/key layouts.

## Integration points
Feeds aggregated BPF map data into the existing `perf_kwork` object via `kwork->add_work`, preserving the normal reporting path.

## Risks
Userspace and BPF struct layouts must remain in sync. CPU filters reject CPUs beyond libbpf possible CPU count. Name filters are capped at `MAX_KWORKNAME - 1`. Unsupported class/report combinations fail prepare.

## Test/build signals
Failures are reported for skeleton open/load/attach, invalid filters, map fd lookup, and report map lookup. Functional tests should exercise runtime and latency modes for each supported class.

# Research: sources/linux/tools/perf/util/kvm-stat.h

## Purpose
Defines the shared data model and callback interfaces for the `perf kvm stat` command.

## Important APIs/Data Structures
Key structures are `event_key`, reference-counted `kvm_info`, `kvm_event_stats`, `kvm_event`, `child_event_ops`, `kvm_events_ops`, `exit_reasons_table`, `perf_kvm_stat`, and `kvm_reg_events_ops`. It declares generic event callbacks, arch setup/dispatch hooks, tracepoint list providers, skip-list providers, default event helpers, and inline refcount helpers for `kvm_info`.

## Control Flow
The command allocates a `perf_kvm_stat`, selects architecture event ops, processes samples into `kvm_event` objects keyed by `event_key`, aggregates total and per-vCPU stats, then formats hist entries. Child event ops can refine keys from secondary tracepoints. Reference helpers manage `kvm_info` lifetime.

## Dependencies
Depends on perf tool, sort, stat, symbol, record options, Linux zalloc/refcount/list support, and libtraceevent-gated architecture callbacks.

## Integration Points
This header is the contract between generic command implementation, architecture-specific KVM stat files, and reporting/sorting infrastructure.

## Risks
When `HAVE_LIBTRACEEVENT` is absent most arch APIs are unavailable or stubbed, so callers need feature guards. `kvm_event` embeds hist data and owns per-vCPU arrays, making allocation and cleanup important. `kvm_info__new()` allocates but callers must initialize names appropriately.

## Test/Build Signals
Build signals include both libtraceevent-enabled and disabled builds. Runtime validation should include refcount cleanup, per-vCPU expansion beyond default size, child event decoding, stdio/live modes, and skip-event filtering.

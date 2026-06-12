# Research: sources/linux/tools/perf/util/kwork.h

## Purpose
Defines the shared data model for perf kwork tracing/reporting across IRQ, softirq, workqueue, and scheduler work classes.

## Important APIs/Data Structures
Declares class/report/trace enums; atom storage (`kwork_atom`, `kwork_atom_page`); work records (`kwork_work`) with rb-tree identity, atom lists, runtime/latency/top stats; class descriptors (`kwork_class`) with tracepoint handlers and callbacks; trace dispatch callbacks; top CPU runtime stats; and the main `perf_kwork` command state. It also declares BPF helper APIs or no-op/failure stubs depending on `HAVE_BPF_SKEL`.

## Control Flow
Implementations build a `perf_kwork` with class descriptors, allocate work objects keyed by class/id/cpu, append raise/entry/exit atoms from tracepoints, and compute runtime, latency, timehist, or top reports. Optional BPF paths prepare/read/cleanup kernel-side aggregation and start/finish trace or top collection.

## Dependencies
Depends on perf tool/time utilities, Linux list/rbtree/bitmap/types helpers, and optional BPF skeleton support.

## Integration Points
Used by perf kwork command sources as the central schema for tracepoint parsing, aggregation, sorting, and BPF acceleration.

## Risks
The atom-page allocator and bitmap ownership must stay consistent to avoid leaks or reused atoms. Work identity spans class, id, and CPU, so callback implementations must initialize keys consistently. Compile-time BPF stubs return `-1`; callers must fall back cleanly.

## Test/Build Signals
Build signals include both `HAVE_BPF_SKEL` and non-BPF builds. Runtime tests should cover all class types, raise/entry/exit pairing, lost event accounting, CPU/time filters, sort orders, top mode, and BPF fallback behavior.

# Research: sources/linux/tools/perf/builtin-kwork.c

## Purpose

`builtin-kwork.c` implements `perf kwork`, a kernel-work profiler for IRQs, softirqs, workqueues, scheduler activity, and related runtime/latency views. It supports recording tracepoints, reporting aggregate runtime, reporting raise-to-entry latency, printing a time history, and showing top-like task CPU usage. Some report/top modes can use BPF helpers when built with BPF skeleton support.

## Important APIs and Data Structures

- `cmd_kwork()` is the builtin entry point and dispatches `record`, `report`, `latency`, `timehist`, and `top`.
- `struct perf_kwork` carries command state: selected classes, atom pages, sorting lists, report mode, filters, time interval, event counters, BPF flag, and `perf_tool`.
- `struct kwork_class` describes a supported work class with name, tracepoint handlers, class init, work init, and display-name callbacks.
- `struct kwork_work` represents a tracked work item/task with id, CPU, class, name, atom lists, runtime/latency totals, max values, count, and CPU usage.
- `struct kwork_atom` represents a timestamped event occurrence. Atom pages and bitmaps provide a small allocator for many transient atoms.
- `struct sort_dimension` binds sort key names to comparators such as id, runtime, max, count, latency average, CPU rate, and tid.

## Control Flow

`cmd_kwork()` initializes a static `perf_kwork`, installs generic sample handlers, parses top-level options, and dispatches by subcommand. `setup_event_list()` turns `--kwork` strings into class objects. `setup_sorting()` parses sort keys into a comparator list.

`record` builds a `perf record` command with raw tracepoint samples for the selected classes. Default classes are IRQ, softirq, and workqueue; `top` defaults to sched, IRQ, and softirq.

Offline reporting opens a perf session in `perf_kwork__read_events()`, initializes symbols, configures selected class tracepoint handlers, parses CPU/time filters, and processes events. Tracepoint callbacks route through `perf_kwork__process_tracepoint_sample()` to class-specific handlers.

The runtime report pairs entry and exit atoms and updates total/max runtime. The latency report pairs raise and entry atoms and updates total/max delay. Timehist stores raise/entry/exit atoms, optionally resolves callchains, and prints each completed runtime interval immediately. Top mode tracks scheduler runtime, subtracts IRQ/softirq runtime from task runtime, computes CPU usage, merges tasks, and prints a top-like table.

BPF report/top paths install signal handlers, prepare tracing through `perf_kwork__trace_prepare_bpf()` or `perf_kwork__top_prepare_bpf()`, wait until interrupted, read results, and clean up.

## Dependencies

This file depends on perf sessions, evlists, evsels, symbols, callchains, time parsing, data files, and tracepoint handling. It includes `util/kwork.h` for shared data structures and BPF helper declarations. It also uses libtraceevent data (`event-parse.h`) to decode softirq symbolic names and tracepoint formats.

## Integration Points

- Registers tracepoint handlers with `perf_session__set_tracepoints_handlers()` for IRQ, softirq, workqueue, and sched classes.
- Reuses `cmd_record()` by synthesizing a tracepoint-heavy `perf record` invocation.
- Uses `machine__resolve_kernel_addr()` and callchain APIs to turn workqueue function addresses and call stacks into names.
- Honors shared perf global settings such as `input_name`, `dump_trace`, `verbose`, `symbol_conf`, and pager setup.
- Integrates optional BPF collection through helper functions declared in `util/kwork.h`.

## Risks

- Work item pairing is stateful; missing, duplicated, or out-of-order tracepoints lead to skipped atoms and undercounted or stale work.
- The atom allocator recursively frees `prev` chains; pathological chains could increase stack use.
- Static command state in `cmd_kwork()` means repeated in-process calls would retain some state unless carefully reset.
- Name ownership is mixed: some names come from tracepoint strings, some from `strdup()`, and some from symbol resolution.
- CPU usage in top mode depends on sched tracepoint completeness and correct subtraction of IRQ/softirq runtime.

## Test/Build Signals

Builds should cover `HAVE_BPF_SKEL` and non-BPF configurations. Runtime checks should include `perf kwork record`, `report`, `latency`, `timehist`, and `top` against perf.data with IRQ/softirq/workqueue/sched tracepoints. Useful test signals include CPU filtering, time filtering, name filtering, custom sort orders, callchain display, skipped/lost event summaries, and BPF collection where available.

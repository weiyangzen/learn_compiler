# Research: sources/linux/tools/perf/builtin-kvm.c

## Purpose

`builtin-kvm.c` implements the `perf kvm` command family. It wraps general `perf` subcommands (`record`, `report`, `top`, `diff`, `buildid-list`) with KVM-oriented default data files, host/guest symbol settings, and architecture-specific KVM events. When libtraceevent support is available, it also implements `perf kvm stat` with `record`, `report`, and optional live reporting for KVM exit/MMIO/PIO statistics.

## Important APIs and Data Structures

- `cmd_kvm()` is the public builtin entry point. It parses host/guest options, chooses a default `perf.data.host`, `perf.data.guest`, or `perf.data.kvm` file, and dispatches to wrapped perf subcommands.
- `struct perf_kvm_stat` is the central state object for KVM stat processing. This file uses fields such as `tool`, `session`, `evlist`, `events_ops`, `report_event`, `trace_vcpu`, `sort_key`, counters, and live-mode timer state.
- `struct kvm_event` stores one decoded KVM event row, including its `hist_entry`, event key, total stats, per-vCPU stats, and back pointer to `perf_kvm_stat`.
- `struct vcpu_event_record` is per-thread private state that remembers the current begin event and timestamp for a vCPU.
- `struct kvm_dimension`, `struct kvm_fmt`, and `struct kvm_hists` adapt KVM metrics into perf hists/HPP output columns.
- `struct kvm_reg_events_ops`, `struct kvm_events_ops`, and `struct child_event_ops` are architecture/event adapters supplied through `util/kvm-stat.h`.

## Control Flow

`cmd_kvm()` first parses command-wide options and then forwards standard subcommands by synthesizing argument vectors for `cmd_record()`, `cmd_report()`, `cmd_top()`, and `cmd_buildid_list()`. The wrapper helpers add `-o`/`-i` file arguments and call `kvm_add_default_arch_event()` where needed.

For `perf kvm stat record`, `kvm_events_record()` builds a `perf record` invocation with KVM tracepoints from `setup_kvm_events_tp()`/`kvm_events_tp()`, raw samples, fixed mmap size, and count 1. For `stat report`, `kvm_events_report_vcpu()` initializes hists, validates the vCPU and sort key, reads a perf.data file through `read_events()`, sorts the result, and prints either stdio or browser output.

Offline stat processing uses `perf_tool__init()`, `perf_session__new()`, and `perf_session__process_events()`. `process_sample_event()` resolves the sample to an address/thread, then `handle_kvm_event()` classifies each tracepoint as begin, child, or end through `events_ops`. Begin events store timestamp/key state; end events compute duration, update total/per-vCPU stats, and optionally report long-duration events.

Live stat mode creates a tracepoint evlist, opens and mmaps events, adds a timerfd and stdin pollfd, repeatedly reads mmap buffers, queues ordered samples, flushes ordered events, and periodically sorts/prints/reset counters. Pressing `q` or receiving a termination signal exits the loop.

## Dependencies

This file depends heavily on perf core utilities: sessions, evlists, evsels, perf tools, ordered events, hists, symbols, target options, synthetic events, and UI/browser support. KVM-specific behavior comes from `util/kvm-stat.h`, including architecture event lists, event key extraction, CPU ISA initialization, skipped-event lists, and tracepoint setup. Optional code is gated by `HAVE_LIBTRACEEVENT`, `HAVE_TIMERFD_SUPPORT`, and `HAVE_SLANG_SUPPORT`.

## Integration Points

- Integrates with the global `perf_host`, `perf_guest`, `exclude_GH_default`, and `symbol_conf` settings to control host/guest collection and symbol lookup.
- Reuses standard perf command implementations by constructing `argv` arrays instead of duplicating record/report/top behavior.
- Registers tracepoint sample handlers through `perf_tool.sample` and uses perf session machinery for both offline and live ordered event processing.
- Uses perf hists/HPP formatting for sortable stat output and optional browser display.
- Delegates architecture-specific KVM decoding to `kvm_reg_events_ops()` selected by `perf_session__e_machine()`.

## Risks

- The stat pipeline depends on exact begin/end tracepoint pairing; lost, reordered, or filtered samples can produce skipped intervals or broken accounting.
- Per-vCPU arrays grow with `realloc()` and can fail under high vCPU IDs or memory pressure.
- Live mode has a noted race around queued mmap events and sample buffer lifetime, documented by an in-code FIXME.
- Several paths synthesize command argument arrays; off-by-one allocation or ownership errors would affect command dispatch.
- Feature availability changes behavior substantially: without libtraceevent, KVM stat support is absent; without slang, browser output is forced off.

## Test/Build Signals

Build coverage should include configurations with and without libtraceevent, timerfd, and slang support. Runtime signals include `perf kvm record`, `perf kvm report`, `perf kvm top`, `perf kvm stat record`, `perf kvm stat report`, and, where enabled, `perf kvm stat live`. Useful validation data includes perf.data with known KVM exit tracepoints, vCPU filtering, PID filtering, sort-key changes, and long-duration event reporting.

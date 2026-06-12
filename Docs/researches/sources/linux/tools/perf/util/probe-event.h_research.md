# Research: sources/linux/tools/perf/util/probe-event.h

## Purpose
`probe-event.h` defines the core data model and public API for perf probe events. It separates user-facing perf probe descriptions from tracefs kprobe/uprobe command objects, and it provides the shared structures used by probe parsing, DWARF resolution, tracefs application, cache handling, line listing, and variable discovery.

## Important APIs/data structures
Key structures are `probe_conf`, `probe_trace_point`, `probe_trace_arg_ref`, `probe_trace_arg`, `probe_trace_event`, `perf_probe_point`, `perf_probe_arg_field`, `perf_probe_arg`, `perf_probe_event`, `line_range`, and `variable_list`. The file exports parser/synthesizer functions such as `parse_perf_probe_command`, `parse_probe_trace_command`, `synthesize_perf_probe_command`, `synthesize_probe_trace_command`, and `synthesize_perf_probe_arg`. It also exports lifecycle helpers (`clear_perf_probe_event`, `clear_probe_trace_event`, `cleanup_perf_probe_events`), conversion/application entry points (`convert_perf_probe_events`, `apply_perf_probe_events`), display helpers, and target map helpers.

## Control flow
The header encodes the normal probe pipeline: parse a CLI command into `perf_probe_event`, optionally resolve it through debuginfo into one or more `probe_trace_event` objects, synthesize tracefs command strings, then apply or show those events. Line-range and available-variable functions use `line_range` and `variable_list` as result carriers. Architecture hooks (`arch__fix_tev_from_maps`, `arch__post_process_probe_trace_events`) allow late target-specific adjustments.

## Dependencies
The file depends on Linux compiler annotations, `stdbool`, integer types, and forward declarations for perf types including `map`, `symbol`, `strfilter`, `strlist`, `intlist`, and `nsinfo`. Implementations are spread across probe parsing, probe finding, and probe-file modules.

## Integration points
`probe-file.c` consumes `probe_trace_event` for tracefs writes and cache entries. `probe-finder.c` consumes `perf_probe_event` and produces `probe_trace_event` or `variable_list` from DWARF. Command-line perf probe code depends on this header as the stable interface between UI parsing and kernel/user probe back ends.

## Risks
Ownership is pointer-heavy: event names, groups, args, refs, and target strings must be cleared with the matching clear helpers. `probe_conf` is global configuration, so behavior such as inline handling, maximum probes, cache use, and magic placeholder values can affect unrelated call paths. Incorrect `retprobe`, `uprobes`, or namespace fields can route operations to the wrong tracefs file or target binary.

## Test/build signals
Build coverage depends on perf probe and tracing configurations. Useful runtime signals include successful parsing/synthesis round trips, `perf probe --add`, `perf probe --del`, `perf probe --vars`, `perf probe --line`, dry-run output, and architecture-specific probe post-processing tests.

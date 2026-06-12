# Research: sources/linux/tools/perf/util/probe-event.c

## Purpose
`probe-event.c` converts user-facing `perf probe` definitions into kernel `kprobe_events`/`uprobe_events` commands, lists existing probes, resolves probe points through DWARF, symbols, caches, and maps, and applies or displays the resulting trace events.

## Important APIs/Data Structures
- `probe_event_dry_run` and `probe_conf` control global probe behavior.
- `init_probe_symbol_maps()` and `exit_probe_symbol_maps()` manage host symbol and machine state.
- `parse_perf_probe_command()`, `parse_line_range_desc()`, and `parse_probe_trace_command()` parse user commands, line ranges, and existing trace-event lines.
- `convert_perf_probe_events()`, `show_probe_trace_events()`, `show_bootconfig_events()`, `apply_perf_probe_events()`, and `cleanup_perf_probe_events()` form the main conversion/apply lifecycle.
- `struct perf_probe_event`, `struct perf_probe_point`, `struct perf_probe_arg`, `struct probe_trace_event`, and `struct probe_trace_point` are the central data models.

## Control Flow
Parsing splits the user command, decodes event/group names, probe point syntax, SDT targets, offsets, return probes, line/lazy patterns, and argument expressions. Conversion sets default groups, tries absolute-address probes, consults the probe cache, uses DWARF when needed, and falls back to symbol maps. Post-processing adjusts modules, executable paths, offsets, and kernel blacklist checks. Applying opens kprobe or uprobe event files, chooses collision-free event names, writes synthesized trace commands, and optionally updates the probe cache. Display paths either print existing kernel probes after converting them back to perf syntax or print generated trace/bootconfig definitions without applying them.

## Dependencies
- Symbol, map, DSO, namespace, build-id, probe-cache, probe-file, probe-finder, debuginfo/debuginfod, parse-events, string/list/filter, pager, and tracing filesystem helpers.
- Kernel debugfs/tracefs files for kprobe/uprobe event lists and kprobe blacklist.
- ELF metadata, process namespace handling, and optional `HAVE_DEBUGINFOD_SUPPORT`.

## Integration Points
- Backs `perf probe` add, list, show, bootconfig, available-functions, available-vars, and line-range workflows.
- Bridges high-level perf probe syntax to ftrace probe event syntax.
- Integrates SDT probes through build-id caches and probe caches.
- Uses architecture hooks for final trace event fixups and user-access support checks.

## Risks
- Probe syntax parsing is complex and has many exclusion rules; small grammar changes can affect existing CLI behavior.
- Correctness depends on symbol maps, DWARF availability, module relocation, namespace context, and kernel feature support.
- Event-name collision handling depends on current tracefs contents and multiprobe support.
- Kprobe blacklist and out-of-text checks can silently skip requested trace events.
- Memory ownership is broad; every parse/convert path must pair with clear/cleanup helpers.

## Test/Build Signals
- Build coverage requires probe finder/file/cache support and optional debuginfod conditionals.
- Runtime signals include successful `perf probe` add/list/delete workflows, SDT probing, uprobe compatibility warnings, bootconfig output, available-vars, and available-functions.
- Tests should cover parser edge cases, return probes with invalid local variables, line/lazy exclusions, duplicate event names, cache hits, DWARF fallback, module probes, uprobes in namespaces, and blacklist filtering.

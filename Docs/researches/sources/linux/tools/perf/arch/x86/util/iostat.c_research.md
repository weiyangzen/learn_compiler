# Research: sources/linux/tools/perf/arch/x86/util/iostat.c

## Purpose
This file implements x86 `perf stat --iostat` support for Intel uncore IIO root-port bandwidth metrics. It discovers IIO PMU instances and platform root-port mappings from sysfs, optionally filters root ports, builds grouped IIO events, and formats per-port metric output.

## Important APIs/Data Structures
- `struct iio_root_port` stores PCI domain, bus, die, PMU index, and list index.
- `struct iio_root_ports_list` owns an array of root-port pointers.
- `iostat_parse()` handles the command-line option state and root-port discovery/filtering.
- `iostat_prepare()` replaces user events with IIO event groups and forces metric-only global aggregation.
- Output hooks include `iostat_list`, `iostat_release`, `iostat_prefix`, `iostat_print_header_prefix`, `iostat_print_metric`, and `iostat_print_counters`.

## Control Flow
Parsing scans `uncore_iio_N` PMUs under sysfs, then reads per-die mapping files like `uncore_iio_%d/die%d` to create root-port entries. A user filter is split on commas, parsed as `domain:bus`, and used to move matching root-port objects into a new list. Preparation drops existing `-e` or `-M` selections, enables metric-only global stat mode, and calls `iostat_event_group()` to parse one four-event IIO group per selected root port. Each generated `evsel` receives its root-port pointer through `evsel->priv`. Printing groups output rows by root port, prefixes rows with PCI notation and optional timestamps, computes scaled counts from `perf_counts()` using the root port's die, and formats four generic MB metrics.

## Dependencies
The file uses sysfs helpers, perf stat config/count structures, evlist/evsel parsing via `parse_event`, CPU/node topology through `cpu__max_node()`, regex parsing, and perf debug/error utilities. It relies on Intel uncore IIO PMU naming and mapping files.

## Integration Points
This is integrated into perf stat's iostat mode through option parsing and stat output callbacks. `evsel->priv` is the main bridge between parsed IIO events and root-port formatting. Event syntax produced here is consumed by the generic parse-events layer, while metric output is emitted through `perf_stat_output_ctx`.

## Risks
Ownership is delicate: root-port pointers are transferred into `evsel->priv`, and `iostat_release()` frees each unique pointer; double-free or leak risks appear if list insertion or filtering semantics change. The sysfs mapping format is assumed to be `%04x:%02hhx`; malformed files abort support. JSON mode is explicitly called out as having an incorrect prefix format. Replacing an existing evlist inside `iostat_prepare()` must stay synchronized with caller ownership expectations.

## Test/Build Signals
Build coverage comes from x86 perf stat with uncore and iostat support. Runtime signals include `perf stat --iostat=list`, filtered `domain:bus` runs, rejection on unsupported uncore PMU configurations, and output rows containing the four IIO metrics. Tests need hardware or sysfs fixtures exposing `uncore_iio_*` devices and die mapping files.

# Research: sources/linux/tools/perf/util/pmu.c

## Purpose
`pmu.c` implements the core `struct perf_pmu` model: loading PMU metadata from sysfs, parsing event formats and aliases, configuring `perf_event_attr`, exposing PMU capabilities, and validating PMU-specific configs.

## Important APIs/Data Structures
- `struct perf_pmu`, `struct perf_pmu_format`, `struct perf_pmu_alias`, and `struct perf_pmu_caps` hold PMU state, format bit mappings, event aliases, and capability files.
- `perf_pmu__lookup()` constructs a PMU from an event-source device directory.
- `perf_pmu__config()` and `perf_pmu__config_terms()` pack parsed event terms into `perf_event_attr` config fields.
- `perf_pmu__check_alias()`, `perf_pmu__for_each_event()`, and `perf_pmu__find_event()` resolve and enumerate event aliases.
- File helpers such as `perf_pmu__open_file()`, `perf_pmu__scan_file()`, and pathname helpers centralize sysfs access.

## Control Flow
PMU creation opens an event-source device, reads type, formats, cpumasks, caps, identifiers, aliases, and architecture defaults, then initializes alias hash maps and config masks. Format files are parsed by the generated PMU parser to map named terms onto `config`, `config1`, and related fields. During event parsing, alias terms may be merged with user terms, parameters are resolved, and packed values are written into the target `perf_event_attr`. Event listing lazily loads sysfs and JSON aliases, formats display strings, and emits metadata through callbacks.

## Dependencies
- Sysfs/event-source filesystem access through `api/fs`, `api/io`, and `api/io_dir`.
- Generated parser headers from `pmu.l` and `pmu.y`.
- PMU event JSON tables, parse-events terms, evsel configuration, hashmap/list utilities, CPU maps, and architecture-specific `perf_pmu__arch_init()`.
- Tool-provided PMU families such as DRM, HWMON, tool, and tracepoint PMUs are referenced through helper headers.

## Integration Points
- Central service used by event parsing, `perf list`, attr printing, PMU scanning, and event validation.
- Consumes kernel sysfs descriptions under `bus/event_source/devices`.
- Combines kernel-provided aliases with generated `pmu-events` JSON aliases.

## Risks
- Sysfs parsing is sensitive to kernel ABI format strings, missing files, and partial PMU directories.
- Alias merging has many edge cases: deprecated aliases, duplicate sysfs/JSON aliases, parameter substitution, and user overrides.
- Config-mask validation must track new `perf_event_attr` config fields and PMU format values.
- Lazy loading and global PMU state make tests order-sensitive unless `perf_pmus__destroy()` is used.

## Test/Build Signals
- Build depends on generated `pmu-bison.h` and `pmu-flex.h` from the grammar and lexer.
- Existing perf PMU tests should cover format parsing, alias lookup, config packing, caps parsing, fake/test PMU construction, and invalid config warnings.
- Runtime signals include correct `perf list`, successful parsing of `pmu/event,term=.../`, and accurate attr config values.

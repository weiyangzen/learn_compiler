# Research: sources/linux/tools/perf/util/hwmon_pmu.h

## Purpose
`hwmon_pmu.h` declares perf's hardware-monitor PMU interface. It models Linux hwmon sysfs files such as `temp1_input` as perf PMU events, exposing parsing, PMU construction, event iteration, alias/config validation, and evsel open/read hooks.

## Important APIs/Data Structures
`enum hwmon_type` lists supported hwmon filename prefixes, including CPU, current, energy, fan, humidity, input voltage, intrusion, power, PWM, and temperature. `enum hwmon_item` lists sysfs item suffixes such as `input`, `label`, `max`, `min`, `crit`, `alarm`, `average`, and many limit/history fields. `union hwmon_pmu_event_key` packs a 16-bit number and 8-bit type into a `long` key for event lookup, with comments noting endian-sensitive tests.

The public API includes `parse_hwmon_filename()`, `hwmon_pmu__new()`, `hwmon_pmu__exit()`, event enumeration helpers, `hwmon_pmu__config_terms()`, `hwmon_pmu__check_alias()`, `perf_pmus__read_hwmon_pmus()`, and evsel hooks `evsel__hwmon_pmu_open()` / `evsel__hwmon_pmu_read()`.

## Control Flow
Callers discover hwmon directories through `perf_pmus__read_hwmon_pmus()`, construct PMUs with `hwmon_pmu__new()`, parse sysfs filenames with `parse_hwmon_filename()`, then expose discovered files as PMU events through the iteration and lookup helpers. During parse-events handling, config terms and aliases are validated before an evsel is opened and later read through the hwmon-specific evsel functions.

## Dependencies
The header depends on `pmu.h`, perf parser/event types declared elsewhere, `struct list_head`, `struct perf_thread_map`, `struct perf_event_attr`, `struct parse_events_terms`, `struct parse_events_error`, `struct perf_pmu_info`, and `struct evsel`. It also depends on the kernel hwmon sysfs naming contract documented in `Documentation/hwmon/sysfs-interface.rst`.

## Integration Points
This is an integration boundary between perf's PMU registry, parse-events alias handling, evsel lifecycle, and sysfs hwmon devices. The parser and enums are exposed for tests, so implementation changes must preserve stable observable parsing behavior.

## Risks
Filename parsing is sensitive to subtle hwmon naming variants and alarm handling. The packed union can be fragile across endian and bitfield layout assumptions. Adding new hwmon item names risks collisions or missed aliases if parser, lookup, and tests are not kept aligned.

## Test/Build Signals
Compile coverage should come from perf util builds that include hwmon PMU support. Unit tests should exercise `parse_hwmon_filename()` and `union hwmon_pmu_event_key`, especially edge names, alarms, unknown items, and endian-sensitive key creation.

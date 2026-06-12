# Research: sources/linux/tools/perf/util/hwmon_pmu.c

## Purpose

`hwmon_pmu.c` exposes Linux hwmon sysfs sensor files as synthetic perf PMUs. It discovers `/sys/class/hwmon` devices, parses sensor filenames into perf events, builds event metadata, configures perf event attrs, opens sensor input files, and reads values into perf counts.

## Important APIs/Data Structures

Public APIs include `perf_pmu__is_hwmon()`, `evsel__is_hwmon()`, `parse_hwmon_filename()`, `hwmon_pmu__new()`, `hwmon_pmu__exit()`, `hwmon_pmu__for_each_event()`, `hwmon_pmu__num_events()`, `hwmon_pmu__have_event()`, `hwmon_pmu__config_terms()`, `hwmon_pmu__check_alias()`, `perf_pmus__read_hwmon_pmus()`, `evsel__hwmon_pmu_open()`, and `evsel__hwmon_pmu_read()`.

The local `struct hwmon_pmu` embeds `struct perf_pmu`, owns a hashmap of sensor events, and stores the hwmon directory path. `struct hwmon_pmu_event_value` tracks present item files, alarm item files, labels, and normalized names. The code uses `union hwmon_pmu_event_key` from the hwmon PMU interface to encode sensor type and number into `attr.config`.

## Control Flow

Discovery starts in `perf_pmus__read_hwmon_pmus()`, which walks `/sys/class/hwmon`, reads each device `name`, and creates a PMU named `hwmon_<name>`. Event loading is lazy: `hwmon_pmu__read_events()` opens the hwmon directory, parses regular files like `temp1_input` or `power1_cap_alarm`, groups them by type/number, reads optional labels, normalizes label-based names, and drops groups without an `input` file.

Event enumeration calls `hwmon_pmu__for_each_event()`, which formats aliases, descriptions, scale units, and encodings for callbacks. Parse/config paths accept either numbered names like `temp1` or label-derived names like `temp_cpu_core`, then encode the matching key into `perf_event_attr.config`. Open/read paths open `<type><num>_input` for each cpu/thread slot and read the current sysfs value with `pread()`, accumulating counts when previous raw counts exist.

## Dependencies

The file depends on perf PMU, evsel, counts, parse-events, hashmap, xyarray, CPU/thread map, debug, API fs/io/io_dir helpers, Linux bitmap/string/zalloc/kernel helpers, sysfs mount discovery, and libc file/string/ctype/fcntl primitives.

## Integration Points

The PMU scanner calls `perf_pmus__read_hwmon_pmus()` to append hwmon PMUs to the global PMU list. Parse-events uses the config and alias helpers so users can request hwmon events. Evsel open/read hooks use `evsel__hwmon_pmu_open()` and `evsel__hwmon_pmu_read()` instead of `perf_event_open`, turning sysfs files into perf count values.

## Risks

The code depends on sysfs naming conventions and directory entry types; unusual filesystems or drivers may omit `d_type` or labels. `parse_hwmon_filename()` relies on sorted string tables for `bsearch()`. The read path uses a 32-byte buffer then writes `buf[len] = '\0'`, so a full 32-byte read would overrun by one byte. Event loading caches `sysfs_aliases_loaded`, so hot-plugged or changing sensor files may not be reflected until PMU reinitialization. Scale handling assumes most values are milli-units except fan, pwm, and intrusion.

## Test/Build Signals

Build signals include successful linkage with parse-events, PMU, hashmap, and sysfs IO helpers. Runtime signals include discovery of hwmon PMUs, `perf list` showing labeled and numbered events with units, successful parsing of event names into `attr.config`, graceful handling of missing labels or missing input files, correct open failure cleanup across cpu/thread slots, and count reads matching sysfs sensor values.

# Research: sources/linux/tools/power/x86/intel-speed-select/isst-display.c

## Purpose

`isst-display.c` formats Intel Speed Select results as text or JSON-like structured output. It renders package/die/power-domain identity, perf-profile details, base-freq and turbo-freq properties, core-power/CLOS state, command results, errors, and TRL values.

## Important APIs and Data Structures

- `format_and_print()` is the central formatter for both text and JSON modes.
- `print_package_info()` emits the nested identity prefix and accounts for API version and punit fields.
- `printcpulist()` and `printcpumask()` convert `cpu_set_t` masks into list and hex-mask strings.
- Public display functions include `isst_ctdp_display_information_start()`, `isst_ctdp_display_information_end()`, `isst_ctdp_display_information()`, `isst_pbf_display_information()`, `isst_fact_display_information()`, CLOS display functions, `isst_display_result()`, `isst_display_error_info_message()`, and `isst_trl_display_information()`.
- Static state `last_level` and `start` tracks nested output formatting and whether a JSON top-level object is open.

## Control Flow

Command handlers call `isst_ctdp_display_information_start()` before emitting structured records and `isst_ctdp_display_information_end()` after. Individual renderers call `print_package_info()` to open the package/die/cpu context, then emit nested properties via `format_and_print()`.

`isst_ctdp_display_information()` loops through processed cTDP levels, printing CPU counts and masks, base frequencies, uncore frequencies, memory frequency, cooling type, feature support/enabled status, package power/temperature, TRL buckets, and embedded PBF/FACT information when present. Dedicated PBF/FACT renderers are used both standalone and embedded inside perf-profile output.

Errors are printed directly in text mode. In JSON mode, `isst_display_error_info_message()` opens a top-level object if necessary, emits a numbered Error or Information object, and closes it when it created the wrapper.

## Dependencies

The file depends on `isst.h`, CPU-set macros, topology helper `get_topo_max_cpus()`, CPU count helper `get_cpu_count()`, platform unit helpers `api_version()`, `out_format_is_json()`, `isst_get_disp_freq_multiplier()`, `isst_get_trl_max_levels()`, and `isst_get_trl_level_name()`.

## Integration Points

All user-visible output from the Speed Select command handlers funnels through this file. It consumes the common data structures filled by `isst-core.c` and the backends, and it is called by `isst-config.c` for command results and errors.

## Risks

- JSON generation is manual and stateful; malformed nesting or comma placement is possible if display calls are not balanced.
- Static buffers and static formatter state make the code non-reentrant.
- CPU mask string buffers can truncate on very large CPU counts.
- Text and JSON modes do not share identical structural semantics, so tests must cover both.
- Some labels depend on API version and platform, which can affect downstream parsers.

## Test and Build Signals

Build signals are mostly prototype and type consistency with `isst.h`. Runtime checks should compare text and JSON output for `perf-profile info`, `base-freq info`, `turbo-freq info`, core-power info/config/assoc, error-only paths, CPU mask/list formatting, and TRL display. Balanced start/end calls are important for JSON validity.

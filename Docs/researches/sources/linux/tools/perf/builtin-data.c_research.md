# Research: sources/linux/tools/perf/builtin-data.c

## Purpose

This file implements the `perf data` command dispatcher and its `convert` subcommand. It converts perf data files to JSON and, when built with Babeltrace and traceevent support, CTF.

## Important APIs and Data Structures

`data_cmd_fn_t` is the subcommand function type. `struct data_cmd` maps subcommand names to summaries and functions. `data_cmds[]` currently contains only `convert`.

Conversion options are stored in static globals `to_json`, `to_ctf`, and `struct perf_data_convert_opts opts`, with fields for force, all events, time filtering, and optional wall-clock time conversion. `data_options` defines shared options such as `--input`, `--to-json`, `--to-ctf`, `--force`, `--all`, and `--time`.

## Control Flow

`cmd_data()` parses subcommands, requires one, and dispatches to the matching entry in `data_cmds[]`. `cmd_data_convert()` parses conversion options, rejects extra positional arguments, rejects specifying both JSON and CTF outputs, enforces that a supported output format was selected, and calls either `bt_convert__perf2json()` or `bt_convert__perf2ctf()`.

When Babeltrace support is not compiled in, `--to-json` is the only accepted conversion target and CTF conversion reports a build-support error if reached.

## Dependencies

The file depends on perf builtin declarations, debug output, parse-options, data conversion APIs from `data-convert.h`, the global `input_name`, and compile-time feature macros for Babeltrace and traceevent support.

## Integration Points

`cmd_data()` is the builtin entry for `perf data`. Actual conversion behavior is delegated to the shared conversion layer, so this file mainly owns command-line validation and dispatch.

## Risks

The supported conversion modes depend heavily on build options. The same `data_options` array is used at the top-level parse and in the subcommand, so option placement around the subcommand needs to remain compatible with parse-options behavior. Error paths return `-1` but do not always provide detailed context beyond the basic diagnostic.

## Test and Build Signals

Build coverage should include configurations with and without `HAVE_LIBBABELTRACE_SUPPORT` and `HAVE_LIBTRACEEVENT`. Runtime checks include `perf data convert --to-json out.json -i perf.data`, rejecting no output format, rejecting both `--to-json` and `--to-ctf`, and CTF conversion on builds where support is enabled.

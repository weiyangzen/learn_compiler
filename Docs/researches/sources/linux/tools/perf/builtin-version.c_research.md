# Research: sources/linux/tools/perf/builtin-version.c

## Purpose

`builtin-version.c` implements `perf version`. It prints the compiled perf version string and, optionally, the build feature status table.

## Important APIs/Data Structures

- `struct version` currently stores the `build_options` flag selected by `--build-options`.
- `version_options[]` declares the single long option.
- `version_usage[]` provides parse-options usage text.
- `library_status()` iterates `supported_features[]` and prints each entry with `feature_status__printf()`.
- `cmd_version()` is the builtin entry point.

## Control Flow

`cmd_version()` parses options with `parse_options()` using `PARSE_OPT_STOP_AT_NON_OPTION`, prints `perf version <perf_version_string>`, and prints library/build feature status when `--build-options` is set or global `verbose` is greater than zero. It always returns success after printing.

## Dependencies

- `builtin.h` supplies `struct feature_status`, `supported_features[]`, and `feature_status__printf()`.
- `util/header.h` supplies `perf_version_string`.
- `util/debug.h` supplies global `verbose`.
- `subcmd/parse-options.h` supplies option parsing.
- `tools/config.h`, `color.h`, stdio/string/bool headers support feature reporting and output.

## Integration Points

- The main perf command dispatcher calls `cmd_version()` for the `version` subcommand.
- Feature status output is shared with other perf build-option reporting through `supported_features[]`.
- `-v/--verbose` handling outside this file affects whether `library_status()` runs.

## Risks

- `version` is a file-global static object, so repeated in-process invocations would retain parsed flags unless reset by process restart.
- `library_status()` assumes `supported_features[]` is NULL-name terminated.
- Any mismatch between `supported_features[]` and the actual configured build can make `--build-options` misleading.

## Test/Build Signals

- `perf version` should print only one version line.
- `perf version --build-options` and `perf version -v` should print build feature rows.
- Compile failures usually indicate drift in `perf_version_string`, `supported_features[]`, or the parse-options API.

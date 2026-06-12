# Research: sources/linux/tools/perf/builtin.h

## Purpose

`builtin.h` is the shared declaration header for perf builtin commands and common builtin help/feature-reporting helpers.

## Important APIs/Data Structures

- `struct feature_status` describes one optional build feature with `name`, associated preprocessor `macro`, user-facing `tip`, and `is_builtin` state.
- `supported_features[]` is an externally defined feature table.
- `feature_status__printf()` prints one feature status record.
- `list_common_cmds_help()` and `help_unknown_cmd()` support command discovery and typo help.
- `cmd_*()` prototypes expose builtin subcommand entry points such as `cmd_record`, `cmd_report`, `cmd_stat`, `cmd_trace`, `cmd_version`, and others.

## Control Flow

This header has no runtime control flow. It establishes the function signatures that the perf command dispatcher and builtin implementations share. Command implementations include this header, define the relevant `cmd_*()` function, and the dispatcher calls that function with `argc` and `argv`.

## Dependencies

- Forward declaration `struct cmdnames` avoids including the command-list implementation.
- Implementations depend on external definitions in perf core files, but this header deliberately keeps dependencies minimal.

## Integration Points

- Included by builtin implementations such as `builtin-version.c` and `builtin-trace.c`.
- Used by the top-level perf command table to bind command names to `cmd_*()` functions.
- Feature reporting is shared with `perf version --build-options`.

## Risks

- Adding a builtin implementation without updating this header and the dispatcher can leave the command unreachable.
- Changing `struct feature_status` breaks all feature table definitions and printers.
- The header is a central declaration point, so signature drift between declarations and definitions causes build failures across many perf files.

## Test/Build Signals

- A successful perf build validates that every declared builtin used by the dispatcher has a matching definition.
- `perf help`, unknown-command suggestions, and `perf version --build-options` exercise the helper declarations indirectly.

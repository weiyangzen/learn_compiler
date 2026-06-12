# Research: sources/linux/tools/perf/builtin-check.c

## Purpose

This file implements `perf check feature`, a lightweight command that reports whether named perf build features were compiled in. It is intended for scripts and users that need to verify feature availability without parsing broader version output.

## Important APIs and Data Structures

`struct feature_status supported_features[]` maps user-visible names to build macros through `FEATURE_STATUS()` and `FEATURE_STATUS_TIP()`. Each entry stores the feature name, macro string, optional tip, and `is_builtin` value computed by `IS_BUILTIN()`.

`feature_status__printf()` prints one feature's status with color. `has_support()` searches the table by feature name or macro name, prints status unless quiet, and returns a boolean-like integer. `subcommand_feature()` parses a single comma-separated feature list.

## Control Flow

`cmd_check()` parses global options and subcommands, requires a subcommand, and dispatches only `feature`. `subcommand_feature()` parses feature-specific options, validates exactly one argument, duplicates the comma-separated list, tokenizes it with `strtok()`, and combines all `has_support()` results. It returns success only if every requested feature is built in.

## Dependencies

The file depends on generated build configuration macros from `<tools/config.h>`, perf color output, BPF utility declarations for `struct feature_status`, debug/quiet handling, header declarations, and parse-options.

## Integration Points

`cmd_check()` is the builtin entry for `perf check`. Its feature table should align with `perf version --build-options`, since unknown-feature diagnostics point users there. It uses the global `quiet` flag and `perf` color helpers.

## Risks

The feature table is manually maintained and can drift from actual build options. `feature_status__printf()` uses status string `"on"` for enabled features while `on_off_print()` tests only `"OFF"` for disabled coloring, so enabled output is still green but not uppercase. Unknown features return the same false value as disabled features, which is convenient for scripts but loses distinction in quiet mode.

## Test and Build Signals

Build coverage depends on the generated config macros and `struct feature_status` definition. Runtime tests include `perf check feature libelf`, `perf check feature HAVE_LIBELF_SUPPORT`, `perf check -q feature libelf,bpf`, and an unknown feature name. Exit status should be zero only when all requested features are built in.

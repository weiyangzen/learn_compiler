# Research: sources/linux/tools/perf/builtin-config.c

## Purpose

This file implements `perf config`, which lists, reads, and writes perf configuration variables in the user or system perf config file.

## Important APIs and Data Structures

Global booleans `use_system_config` and `use_user_config` select the target file. `actions` currently supports `ACTION_LIST`. `config_options` defines `--list`, `--system`, and `--user`.

The file uses `struct perf_config_set`, `struct perf_config_section`, and `struct perf_config_item`. `set_config()` rewrites a config file from a collected set. `show_config()` prints all configured values. `show_spec_config()` prints one requested `section.name`. `parse_config_arg()` splits `section.name` or `section.name=value`.

`perf_config__set_variable()` is a reusable helper that updates one variable in the selected config file.

## Control Flow

`cmd_config()` parses options, rejects simultaneous `--system` and `--user`, selects the config filename, creates a config set, and then either lists values or processes each remaining argument. Arguments without `=` are read through `show_spec_config()`. Arguments with values are collected into the set and mark the file as changed. After argument processing, changed config is written back by `set_config()`.

If no action and no arguments are supplied, the command falls through to listing current config.

## Dependencies

The file depends on perf config helpers, cache/path helpers such as `mkpath()` and `perf_etc_perfconfig()`, global `config_exclusive_filename`, debug output, parse-options, and the user's `HOME` environment variable for `~/.perfconfig`.

## Integration Points

`cmd_config()` is the builtin entry for `perf config`. `perf_config__set_variable()` can be called by other perf code to persist a config setting. Both paths use the same config collection and rewrite logic.

## Risks

`set_config()` rewrites the whole file and only emits items with values, so comments and formatting are not preserved. System config entries are skipped when writing user config, but mixed-origin config sets require care. `parse_config_arg()` uses `strchr(arg, '.')`, despite the local variable name `last_dot`, so section names containing additional dots are not specially handled. Missing `HOME` would make user path construction fragile.

## Test and Build Signals

Build coverage requires perf config and cache utilities. Runtime checks include `perf config --list`, `perf config section.name=value`, `perf config section.name`, `perf config --user --list`, and rejecting `perf config --system --user`. Tests should verify file rewriting, readback, and behavior when no config values exist.

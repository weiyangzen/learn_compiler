# Research: sources/linux/tools/perf/util/config.h

## Purpose
Declares perf's config item storage and callback-based config access APIs.

## Important APIs/data structures
Defines `perf_config_item`, `perf_config_section`, and `perf_config_set`. Declares `config_fn_t`, default config dispatch, config loading/iteration helpers, typed conversion helpers, path helpers, global/exclusive config controls, and list iteration macros.

## Control flow
The iteration macros expand into nested list iteration over sections and items. Runtime parsing and dispatch live in `config.c`.

## Dependencies
Includes bool and Linux list utilities. Uses Linux integer types through consumers for `u8` and `u64`.

## Integration points
Used by code that reads perf config values directly, scans for one value, builds custom config sets, or implements callback handlers for config namespaces.

## Risks
The nested `perf_config_set__for_each_entry` macro cannot be exited with a simple `break` from both loops; implementation users use `goto` for callback errors. Callers own loaded sets and must delete them.

## Test/build signals
Compile with callback implementations and config-set iteration users. Runtime checks are tied to `config.c`.

# Research: sources/linux/tools/perf/util/color_config.c

## Purpose
Parses color-related configuration values into perf's boolean color policy.

## Important APIs/data structures
Exports `perf_config_colorbool(const char *var, const char *value, int stdout_is_tty)`.

## Control flow
The function accepts explicit `never`, `always`, and `auto`. Missing or false boolean values disable color. Other true values use auto mode, which enables color only for a TTY or active pager and skips dumb terminals.

## Dependencies
Depends on perf config boolean parsing, pager state, environment variable `TERM`, string comparison, and `isatty`.

## Integration points
Used by perf config handling for options such as `color.ui`, with `color.c` consuming the resulting policy through `perf_use_color_default`.

## Risks
The `stdout_is_tty` parameter can be precomputed or negative for probing; callers must pass the intended stream state. Environment-dependent behavior may vary in tests and scripted output.

## Test/build signals
Test values `never`, `always`, `auto`, boolean true/false, unset value, `TERM=dumb`, pager enabled, and explicit `stdout_is_tty` overrides.

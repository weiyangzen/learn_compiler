# Research: sources/linux/tools/power/cpupower/bench/example.cfg

## Purpose

`example.cfg` is a sample cpufreq-bench configuration file showing the key benchmark parameters and their expected simple `key = value` syntax.

## Important APIs and Data Structures

It sets `sleep`, `load`, `cpu`, `priority`, `output`, `sleep_step`, `load_step`, `cycles`, `rounds`, `verbose`, and `governor` values consumed by `parse.c`.

## Control Flow

The file has no executable flow. `prepare_config()` reads it line by line, ignores comments/blanks, parses assignments, and updates `struct config` fields.

## Dependencies

It depends on cpufreq-bench's parser and an environment where `/var/log/cpufreq-bench` can be created or written.

## Integration Points

The bench Makefile installs it as `cpufreq-bench.conf` under the configured config directory.

## Risks

The example selects `ondemand`, which may not exist on all modern kernels. Values are unvalidated beyond parser conversion, so unsuitable large numbers can create long benchmark runs.

## Test and Build Signals

Signals include `cpufreq-bench -f example.cfg` parsing all fields and producing logs in the configured output directory.

# Research: sources/linux/tools/power/cpupower/bench/parse.c

## Purpose

`parse.c` implements cpufreq-bench configuration parsing, default configuration allocation, priority string decoding, and log file creation.

## Important APIs and Data Structures

Public functions are `string_to_prio()`, `prepare_output()`, `prepare_default_config()`, and `prepare_config()`. It fills `struct config` and uses `uname()` plus `time()` to build log filenames.

## Control Flow

Defaults allocate and initialize config, then optionally load `DEFAULT_CONFIG_FILE`. Config parsing opens a file, skips comments/blanks, scans `key = value` assignments, and updates matching fields. Output preparation creates a directory if needed, builds a timestamped filename including hostname/kernel release when available, opens it, and writes a header row.

## Dependencies

It depends on stdio, memory allocation, `getline()`, directory creation, `uname()`, and constants from `config.h`/`parse.h`.

## Integration Points

It feeds `main.c` with a complete `struct config` and creates the log format consumed by plotting scripts.

## Risks

On default config load failure, the allocated config can leak. `prepare_output()` calls `closedir(dir)` even after `opendir()` failed and `mkdir()` succeeded, which is a bug risk. Parser validation is minimal.

## Test and Build Signals

Signals include parsing every key in `example.cfg`, creating log directories/files, header line correctness, and priority strings matching high/default/low prefixes.

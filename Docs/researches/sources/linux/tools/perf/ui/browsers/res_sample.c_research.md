# Research: sources/linux/tools/perf/ui/browsers/res_sample.c

## Purpose
Displays a popup list of retained individual samples and launches `perf script` focused around the chosen sample's timestamp, CPU, and TID.

## Important APIs/Data Structures
Public APIs are `res_sample_init` and `res_sample_browse`. It consumes `struct res_sample`, `struct evsel`, and `enum rstype`; `context_len` controls time-window size from `samples.context`.

## Control Flow
Initialization reads perf config. Browsing formats each sample into menu labels, asks the user to choose, computes a `[time-context,time+context]` range, derives event-specific script fields via `attr_to_script`, builds a `perf script` command, and runs it through `run_script`.

## Dependencies
Depends on hist/evsel/sort definitions, perf config, timestamp utilities, `perf_exe`, `input_name`, `symbol_conf.inline_name`, script helpers from `scripts.c`, and the generic popup menu API.

## Integration Points
Called from histogram context menu actions for "Show context for individual samples", optionally adding assembler or source fields. It bridges retained samples in hist entries to external `perf script` output in `less`.

## Risks
Command strings are shell-composed and include file names and filters. Time subtraction can underflow for very early samples because `u64` timestamps are used. Large retained sample counts allocate one string per sample.

## Test/Build Signals
Build requires script-browser symbols and perf timestamp helpers. Runtime signals are menu display, correct `perf script --time`, CPU/TID filtering, assembler/source variants, and terminal restoration after leaving `less`.

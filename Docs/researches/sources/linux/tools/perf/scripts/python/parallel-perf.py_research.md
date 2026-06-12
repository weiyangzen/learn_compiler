# Research: sources/linux/tools/perf/scripts/python/parallel-perf.py

## Purpose
This command-line helper runs one `perf script` command as many independent jobs split by `--time` and optionally `--cpu`, storing each job's command, stdout, and stderr under an output directory.

## Important APIs and Data Structures
`Verbosity` holds output mode flags. `Work` wraps subprocess lifecycle, output paths, optional pipe consumer, polling, cleanup, and killing. `OptPos` finds and removes short or long options in a perf command. `CPUTimeRange` tracks sample density while splitting Intel PT traces. `ParallelPerf` owns configuration, splitting, work creation, and execution.

## Control Flow
`Main` parses helper options, then `RunParallelPerf` builds `ParallelPerf`. `Config` reads perf data header fields, extracts time and CPU options, determines per-CPU defaults, splits time ranges by interval, count, or Intel PT data density, validates recombination, opens range ends, and creates `Work` objects. `Run` either prints commands or launches jobs through `RunWork`.

## Dependencies
It uses Python `subprocess`, `argparse`, `pathlib`, `shlex`, `time`, `copy`, `os`, and `re`. It shells out to `perf script --header-only` and, for Intel PT density splitting, `perf script --itrace=qqi`.

## Integration Points
The helper expects the user to pass `--` followed by a perf command. It injects `--time=` and `--cpu=` after the `script` token and can pipe each job's stdout through `--pipe-to`.

## Risks
Command parsing is list-based and assumes conventional perf option forms. Output directory must not preexist. Fatal handling kills remaining jobs on nonzero return or non-empty stderr. The density analyzer assumes standard `perf script` CPU/time text formats.

## Test and Build Signals
No direct test file exists. Functional signals include `--dry-run`, successful `All jobs finished successfully`, and per-job `cmd.txt`/`out.txt` directories.

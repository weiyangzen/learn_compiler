# Research: sources/linux/scripts/clang-tools/run-clang-tools.py

## Purpose
This helper runs either clang-tidy kernel checks or clang static analyzer checks across a `compile_commands.json` database. It parallelizes per-file analysis and serializes output so concurrent workers do not interleave diagnostics.

## Important APIs/Data Structures
`parse_arguments()` accepts an analysis `type`, database `path`, optional `-checks`, and optional `-header-filter`. `init()` installs process-global `lock` and `args` for worker processes. `run_analysis(entry)` consumes one compile database entry and invokes `clang-tidy`.

## Control Flow
`main()` parses arguments, creates a multiprocessing lock and pool, loads the JSON database, and maps `run_analysis()` across all entries. Each worker selects default checks if none were supplied, skips non-C/C++ files, invokes `clang-tidy -p <path>`, captures combined output, and writes it under the shared lock.

## Dependencies
It uses Python `argparse`, `json`, `multiprocessing`, `subprocess`, and `sys`, plus an external `clang-tidy` executable. It assumes compile database entries contain `file` and `directory`.

## Integration Points
The script is a consumer of `gen_compile_commands.py` output. For `clang-tidy`, default checks are `linuxkernel-*`; for analyzer mode, defaults are `clang-analyzer-*` minus the insecure buffer handling checker. The `cwd` is each entry's compile directory.

## Risks
The `BrokenPipeError` handler references `os` but this file does not import `os`, so the error path can raise `NameError`. The analyzer mode still calls `clang-tidy`, relying on clang-tidy's analyzer check integration rather than invoking a separate analyzer binary. Very large databases can spawn as many worker processes as the host default pool size.

## Test/Build Signals
Successful runs emit tool diagnostics to stderr and return after all entries are processed. Good smoke tests are a tiny compile database with one `.c` file, a non-C skipped entry, explicit `-checks`, and a piped-output scenario to exercise broken-pipe handling.

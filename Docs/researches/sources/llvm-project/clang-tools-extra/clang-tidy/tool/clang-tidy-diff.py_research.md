# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/clang-tidy-diff.py

## Purpose
Runs clang-tidy only on files and line ranges touched by a unified diff, making it useful for patch-based regression checks and optional fix export.

## Important APIs/Data Structures
Important functions are `run_tidy`, `start_workers`, `merge_replacement_files`, `get_compiling_files`, and `main`. State includes a `queue.Queue` of clang-tidy commands, a `threading.Lock` for synchronized output, `failed_files`, `lines_by_file`, and optional YAML replacement output directories.

## Control Flow
`main()` parses options, preserves arguments after `--` for clang-tidy, optionally loads compile database file membership, scans stdin for `+++` file headers and hunk ranges, filters files by regex and compile database presence, then queues one clang-tidy command per changed file with a JSON `-line-filter`. Worker threads run commands with optional timeout, collect stdout/stderr, and record failures. If a single export-fixes file was requested, temporary YAML files are merged at the end.

## Dependencies
Uses Python standard modules for parsing, JSON, multiprocessing, queues, regexes, subprocesses, temp files, threads, and paths. Optionally depends on PyYAML for merging multiple fix YAML files into one.

## Integration Points
Installed by the tool CMake file under clang's data directory. It integrates with VCS diffs, clang-tidy CLI, compilation databases via `-path`, and clang-apply-replacements-compatible YAML.

## Risks
Unified diff parsing is regex-based and sensitive to path prefixes, quoting, and zero-context hunk formats. Threaded output must stay locked to avoid interleaving. Timeout handling kills processes but command cleanup depends on subprocess behavior. Without PyYAML, combined fix-file mode is unavailable.

## Test/Build Signals
No direct test is listed here. Signals are script installation, successful execution against a diff, correct line-filter JSON, nonzero exit on failed clang-tidy invocations, and valid merged YAML when fixes are exported.

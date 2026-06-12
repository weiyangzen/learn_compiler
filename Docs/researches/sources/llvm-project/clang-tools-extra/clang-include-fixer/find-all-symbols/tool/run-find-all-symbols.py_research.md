# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/tool/run-find-all-symbols.py

## Purpose
The script runs `find-all-symbols` across every source file in a compilation database, then merges temporary YAML outputs into one symbol database.

## Important APIs and Data Structures
It uses `argparse`, `json`, `multiprocessing.cpu_count`, `Queue`, `subprocess.call`, `tempfile.mkdtemp`, and daemon `threading.Thread` workers. CLI options include `-binary`, `-j`, `-p`, and `-saving-path`.

## Control Flow
The script finds or accepts a build path, loads `compile_commands.json`, filters Windows `.rc` files, starts worker threads, queues all files, waits for completion, and invokes merge mode as `[binary, -merge-dir=<tmpdir>, saving_path]`. Ctrl-C kills the process group.

## Dependencies
It depends on a built `find-all-symbols` binary and a valid Clang compilation database.

## Integration Points
This is the bulk database generation wrapper feeding `clang-include-fixer` YAML indexes such as `find_all_symbols_db.yaml`.

## Risks
Temporary directories are not removed. Worker subprocess failures do not abort the run because return codes are ignored. The queue is unbounded by file count and daemon workers run until process exit.

## Test/Build Signals
Smoke tests should use a tiny compilation database, a stub binary, `-j 1`, and verify worker invocations plus merge invocation. Error tests should cover missing compilation database.

# Research: sources/llvm-project/.github/workflows/ci-post-commit-analyzer-run.py

## Purpose
Runs Clang static analyzer commands in parallel from a compilation database and emits HTML analyzer output.

## Important APIs/data structures
Functions are `run_analyzer(data)`, `pool_error(e)`, and `main()`. Input is a `compile_commands.json` path in `sys.argv[1]`.

## Control flow
`main` loads the JSON database, maps each compile command through a multiprocessing pool, and `run_analyzer` changes into the command directory before appending analyzer flags and executing the shell command.

## Dependencies
Uses Python `json`, `multiprocessing`, `os`, `subprocess`, and the compiler commands produced by CMake with `CMAKE_EXPORT_COMPILE_COMMANDS`.

## Integration points
Called by `ci-post-commit-analyzer.yml` after building generated headers and before `scan-build --generate-index-only`.

## Risks
Runs database commands through `shell=True`; failures in async workers are reported by callback but the script does not explicitly collect return values beyond pool joining.

## Test/build signals
Validated indirectly by the post-commit analyzer workflow producing `build/analyzer-results`.

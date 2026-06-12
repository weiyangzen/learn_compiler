# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/run-clang-tidy.py

## Purpose
Runs clang-tidy in parallel over files from a compilation database, with support for filters, fix export/application, profiling aggregation, custom binaries, plugins, and clang-tidy option forwarding.

## Important APIs/Data Structures
Key helpers include `strtobool`, `find_compilation_database`, `get_tidy_invocation`, `merge_replacement_files`, `aggregate_profiles`, `print_profile_data`, `find_binary`, `apply_fixes`, `run_with_semaphore`, and async `run_tidy`. `ClangTidyResult` records filename, invocation, return code, stdout, stderr, and elapsed time.

## Control Flow
`main()` parses CLI options, locates the build path and clang-tidy binary, prepares fix/profile temp directories, checks that clang-tidy can run via `-list-checks`, loads `compile_commands.json`, filters files by source regex and positional regexes, then schedules async clang-tidy subprocesses behind a semaphore. Results are printed as they finish, failures set the final return code, profile JSON files are aggregated if requested, fixes are merged or applied, temporary directories are removed, and the process exits with the accumulated status.

## Dependencies
Uses Python standard modules `argparse`, `asyncio`, `dataclasses`, `glob`, `json`, `multiprocessing`, `os`, `re`, `shlex`, `shutil`, `subprocess`, `sys`, `tempfile`, `time`, and typing helpers. Optionally depends on PyYAML for merged fix files.

## Integration Points
Installed as `run-clang-tidy` by CMake. Integrates with `compile_commands.json`, clang-tidy, clang-apply-replacements, check profiling JSON, plugin loading, and many clang-tidy CLI options.

## Risks
Large compile databases can spawn many subprocess tasks, bounded only by `-j`. Regex filters are user supplied and can fail compilation. Temporary fix/profile directories must be cleaned on normal and cancellation paths. Combined fix export requires PyYAML, and applying fixes invokes an external binary whose failure is only detected through exceptions around the call.

## Test/Build Signals
No direct unit tests are listed. Operational signals include successful `-list-checks` probe, expected progress output, nonzero exit on clang-tidy failures, valid merged fix YAML, successful `clang-apply-replacements`, and profile table output when profile data exists.

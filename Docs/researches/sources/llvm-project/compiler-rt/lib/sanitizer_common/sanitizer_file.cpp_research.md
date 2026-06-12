# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_file.cpp

## Purpose
`sanitizer_file.cpp` implements shared filesystem and report-output helpers for non-Fuchsia sanitizer runtimes. It manages report destinations, report path expansion, file reads, and executable lookup without relying on high-level C library I/O.

## Important APIs/Data Structures
The central global is `ReportFile report_file`, protected by `StaticSpinMutex`. Important functions include `RawWrite`, `CatastrophicErrorWrite`, `ReportFile::SetReportPath`, `ReportFile::GetReportPath`, `ReportFile::ReopenIfNecessary`, `ReadFileToBuffer`, `ReadFileToVector`, and `FindPathToBinary`. It also exports `__sanitizer_set_report_path`, `__sanitizer_set_report_fd`, and `__sanitizer_get_report_path`.

## Control Flow
Report writes go through `report_file`. `SetReportPath` closes any previous non-standard descriptor, handles `stderr` and `stdout`, expands `%` patterns, and creates parent directories. `ReopenIfNecessary` reopens per-process log files after fork, builds `path_prefix[.exe].pid[suffix]`, and either opens the file or falls back/dies based on flags. File-reading helpers grow an mmap-backed buffer until EOF or `max_len`.

## Dependencies
The file depends on `sanitizer_common.h`, `sanitizer_file.h`, and `sanitizer_interface_internal.h`. It calls low-level runtime APIs such as `OpenFile`, `CloseFile`, `ReadFromFile`, `WriteToFile`, `MmapOrDie`, `UnmapOrDie`, `GetEnv`, `GetProcessName`, and `common_flags()`.

## Integration Points
The C interface is used by instrumented programs and sanitizer public APIs to redirect reports. Flag handling integrates through `log_exe_name`, `log_suffix`, and `log_fallback_to_stderr`. `ReadFileToBuffer` is used by flag includes and other runtime parsers.

## Risks
Path expansion fails hard on unknown `%` escapes or overlong paths unless fallback is enabled. Forked-process reopening relies on PID tracking. `FindPathToBinary` uses `'/'` when joining PATH entries even though the PATH separator changes on Windows, so platform path conventions matter.

## Test/Build Signals
Non-Fuchsia builds should compile this file. Useful tests include report redirection to stderr/stdout/files, `%H`, `%t`, `%p`, `%%` expansion, missing directory creation, fallback behavior, forked child logging, and bounded file reads.

# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_file.cpp

## Purpose
This file provides the common sanitizer runtime's non-Fuchsia filesystem and report-path implementation. Its main job is to route runtime diagnostics to stderr, stdout, or per-process log files while surviving forks and partial filesystem failures.

## Important APIs/Data Structures
- Global `ReportFile report_file` backed by `StaticSpinMutex report_file_mu`
- `CatastrophicErrorWrite`, `RawWrite`
- `ReportFile::SetReportPath`, `GetReportPath`, and the internal `ReopenIfNecessary`
- File readers `ReadFileToBuffer` and `ReadFileToVector`
- `FindPathToBinary`
- C interface exports: `__sanitizer_set_report_path`, `__sanitizer_set_report_fd`, `__sanitizer_get_report_path`

## Control Flow
The hot path is report emission:
- `RawWrite` forwards strings into `report_file.Write(...)`
- `ReopenIfNecessary` checks current PID, handles post-`fork()` reopens, builds `<path>[.<exe>].<pid><suffix>`, opens the file, and optionally falls back to stderr
- `SetReportPath` switches between stderr/stdout/file mode, parsing substitutions like `%H`, `%t`, and `%p`, and creating parent directories when needed
File-reading helpers loop with page-sized or doubling buffers to support non-seekable inputs.

## Dependencies
- `sanitizer_common.h` for runtime helpers like `GetProcessName`, `GetEnv`, `UnmapOrDie`, `MmapOrDie`
- `sanitizer_file.h` for the interface and `ReportFile`
- `sanitizer_interface_internal.h` for exported runtime hooks
- `common_flags()` fields from `sanitizer_flags.h` logic, such as `log_exe_name`, `log_suffix`, and `log_fallback_to_stderr`

## Integration Points
This file underpins global report redirection for all non-Fuchsia sanitizers. Include-flag parsing, symbolizer path lookup, and user-facing APIs all depend on these path and file helpers.

## Risks
- Log path reopening is fork-sensitive; stale file descriptors would misroute child-process reports.
- Invalid `%` expansions trigger a hard `CHECK`-style failure path.
- `ReadFileToBuffer` repeatedly remaps and rereads the whole file as the buffer grows, which is simple but expensive for large inputs.

## Test/Build Signals
- Build gating: the whole implementation is excluded on `SANITIZER_FUCHSIA`.
- Runtime checks are aggressive: `CHECK`, `Die`, and explicit fallback warnings catch path, length, and open/create failures early.
- The exported `__sanitizer_*report*` symbols are a concrete integration signal for external instrumented code.

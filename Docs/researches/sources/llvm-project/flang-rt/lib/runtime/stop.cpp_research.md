# Research: sources/llvm-project/flang-rt/lib/runtime/stop.cpp

## Purpose

`stop.cpp` implements Fortran program termination and pause-related runtime entry points: `STOP`, `ERROR STOP`, `PAUSE`, `FAIL IMAGE`, program end, `EXIT`, backtrace, abort, and fatal user error reporting. It also connects image-control callbacks used by coarray runtimes.

## Important APIs/Data Structures

- `RTNAME(StopStatement)` handles integer stop codes.
- `RTNAME(StopStatementText)` handles character stop codes.
- `RTNAME(PauseStatement*)` implements legacy pause behavior when terminal input is available.
- `RTNAME(FailImageStatement)`, `RTNAME(ProgramEndStatement)`, and `RTNAME(Exit)` terminate with specific semantics.
- `RTNAME(RegisterImagesNormalEndCallback)`, `RTNAME(RegisterImagesErrorCallback)`, and `RTNAME(RegisterFailImageCallback)` install callback hooks.
- `RTNAME(Abort)`, `FORTRAN_PROCEDURE_NAME(backtrace)`, and `RTNAME(ReportFatalUserError)` expose diagnostics and fatal termination.

## Control Flow

STOP and ERROR STOP first close all external units on host builds. They honor `executionEnvironment.noStopMessage` for quiet zero-code normal stops, print a standardized message when not quiet, report signaled IEEE exceptions, and then call `NormalExit` or `ErrorExit`.

Text stops print either the raw text or a prefixed Fortran STOP/ERROR STOP line, then exit with success for normal text STOP and failure for text ERROR STOP.

PAUSE checks whether unit 0 is a terminal, flushes all units, prints a prompt, and waits for a newline. EOF during pause closes external units and exits.

`FailImageStatement`, `ProgramEndStatement`, and `Exit` close external units and then dispatch through normal/error termination helpers. Backtrace printing uses platform backtrace support when configured.

## Dependencies

- `unit.h`, `file.h`, and `io-error.h` provide external-unit close/flush and terminal checks.
- `environment.h` supplies runtime stop-message and stream-truncation configuration.
- `terminator.h` supplies termination callbacks and fatal diagnostics.
- `<cfenv>`, `<cstdio>`, and `<cstdlib>` provide IEEE exception, I/O, and process exit/abort support.
- `HAVE_BACKTRACE` and `BACKTRACE_HEADER` gate host backtrace support.

## Integration Points

- Lowered `STOP`, `ERROR STOP`, `PAUSE`, `FAIL IMAGE`, and `END PROGRAM` statements call these runtime APIs.
- Coarray/image runtimes integrate by registering callbacks that `terminator.cpp` invokes during normal end, error termination, or fail-image handling.
- I/O integration is explicit: termination paths close external units and pause paths flush them.
- Device compilation paths print with `printf` and trap rather than using host file/unit cleanup.

## Risks

- Termination paths are process-global and non-returning; tests must isolate them in subprocesses.
- Host and device behavior intentionally diverge, especially for unit cleanup and trap semantics.
- `DescribeIEEESignaledExceptions` depends on platform floating-point exception support and conditional macros.
- Backtrace formatting is best-effort and currently lacks DWARF line decoding.
- The text STOP path casts length to `int` for `%.*s`; very large lengths would truncate the precision argument.

## Test/Build Signals

- Subprocess tests should cover integer and text STOP/ERROR STOP, quiet mode, `noStopMessage`, and exit statuses.
- I/O tests can verify that external units are closed or flushed before termination/pause.
- Backtrace tests depend on `HAVE_BACKTRACE` and should be conditional.
- Device builds should compile the alternate `RT_DEVICE_COMPILATION` paths.

# Research: sources/llvm-project/flang/include/flang/Runtime/stop.h

## Purpose
Declares runtime entry points for program termination and pause semantics, including `STOP`, `ERROR STOP`, `FAIL IMAGE`, normal program end, exit/abort extensions, callbacks, and fatal user diagnostics.

## Important APIs/Data Structures
- Termination APIs: `StopStatement`, `StopStatementText`, `FailImageStatement`, `ProgramEndStatement`, `Exit`, and `Abort`.
- Pause APIs: `PauseStatement`, `PauseStatementInt`, and `PauseStatementText`.
- Callback registration APIs for normal image end, error, and fail image.
- Extension `backtrace_`.
- `ReportFatalUserError` for dynamic Fortran constraint violations.

## Control Flow
Generated code calls the appropriate termination entry. `NORETURN` functions terminate the image/process after running relevant callbacks or reporting diagnostics. Text variants accept character pointer plus length. Callback registration stores hooks for later termination paths.

## Dependencies
Includes `c-or-cpp.h`, `entry-names.h`, `extensions.h`, and `<stdlib.h>`.

## Integration Points
Used by lowering for `STOP`, `ERROR STOP`, `FAIL IMAGE`, and program-end handling. It also integrates with coarray image lifecycle callbacks, extension procedures, and offload API grouping around `Abort`.

## Risks
NORETURN annotations and actual behavior must match to avoid optimizer miscompiles. Callback ordering and image status propagation are sensitive. Default arguments are C++-only via compatibility macros, so C callers need care. `Abort` offload grouping must match device runtime constraints.

## Test/Build Signals
Tests should cover integer and text stop codes, quiet/error stop behavior, normal program end callbacks, fail image callbacks, fatal user errors with source locations, and symbol availability in host/offload builds.

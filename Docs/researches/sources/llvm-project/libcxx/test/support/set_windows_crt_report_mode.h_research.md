# Research: sources/llvm-project/libcxx/test/support/set_windows_crt_report_mode.h

## Purpose
Configures Windows debug CRT reporting so assertions and CRT diagnostics go to stderr instead of opening modal dialogs during automated tests.

## Important APIs/Data Structures
Defines `init_crt_report_mode()` and a static `init_crt_anchor` that runs it before test code when the header body is enabled.

## Control Flow
For C++11-or-newer Windows debug builds, the function calls `_CrtSetReportMode` and `_CrtSetReportFile` for warnings, errors, and assertions, then returns zero for static initialization.

## Dependencies
Includes `<crtdbg.h>` only after checking `_DEBUG`, `_WIN32`, and a modern enough `__cplusplus`.

## Integration Points
Included globally in Windows test configurations to make failures non-interactive in CI.

## Risks
The header deliberately errors if used outside Windows debug mode. It avoids `test_macros.h` because it is included in every translation unit.

## Test/Build Signals
Correct configuration is visible as stderr CRT output instead of blocked dialog windows. Misconfiguration appears as compile-time errors.

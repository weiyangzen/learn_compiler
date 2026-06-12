# Research: sources/llvm-project/flang-rt/lib/runtime/environment.cpp

## Purpose
Initializes and manages the global Fortran runtime execution environment: command-line arguments, environment pointer, default I/O settings, conversion mode, debug knobs, CUDA/offload knobs, and environment variable mutation APIs.

## Important APIs/Data Structures
Defines the global `executionEnvironment` when globals are enabled. Implements `ExecutionEnvironment::Configure`, `SetEnv`, `UnsetEnv`, `GetConvertFromString`, and `RTNAME(RegisterConfigureEnv)`. Static callback arrays hold pre/post configuration hooks.

## Control Flow
`Configure` records `argc/argv`, applies optional default variables, invokes pre-config callbacks, sets `envp` from platform-specific sources, initializes defaults, then parses environment variables such as `FORT_FMT_RECL`, `FORT_CONVERT`, `FORT_TRUNCATE_STREAM`, `NO_STOP_MESSAGE`, `DEFAULT_UTF8`, and offload-related settings. Invalid values are ignored with stderr diagnostics. Post-config callbacks run after parsing.

## Dependencies
Uses `environment-default-list.h`, runtime memory/tools, libc environment APIs, `dlsym` on FreeBSD, and platform-specific `_environ`/`environ` access. GPU builds exclude host environment support.

## Integration Points
Used by runtime startup and by I/O/extension code that reads `executionEnvironment` settings, especially formatting defaults, conversion behavior, UTF-8 defaults, and time behavior. Registration enables other runtime components to hook configuration.

## Risks
Environment parsing is process-global and platform-specific. Callback arrays have fixed capacity. Invalid pointer lifetime for `argv`/`env` or default strings can leak into later runtime use.

## Test/Build Signals
Tests should cover valid/invalid environment variables, callback registration limits, Windows/POSIX differences, and `SetEnv`/`UnsetEnv` behavior. Build signals include GPU/host conditional compilation and FreeBSD shared-library linking.

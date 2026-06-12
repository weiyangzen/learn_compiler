# Research: sources/llvm-project/lldb/tools/driver/Driver.h

## Purpose

`Driver.h` declares the `Driver` class and option-state data model for the `lldb` command-line executable.

## Important APIs and Data Structures

- `Driver` derives from `lldb::SBBroadcaster` and owns an `lldb::SBDebugger`.
- `CommandPlacement` distinguishes commands before file load, after file load, and after crash.
- `OptionData` stores inferior args, REPL language/options, PID/name attach info, core file, command vectors, and boolean option flags.
- Public APIs include `MainLoop`, `ProcessArgs`, `WriteCommandsForSourcing`, `GetDebugger`, and `UpdateWindowSize`.

## Control Flow

`main` constructs `Driver`, calls `ProcessArgs`, then `MainLoop` unless an immediate-exit option was handled. `OptionData::AddInitialCommand` and `WriteCommandsForSourcing` bridge parsed options to command-interpreter scripts.

## Dependencies

Depends on `Platform.h`, LLDB SB API headers, LLVM option types, and STL containers/strings.

## Integration Points

Header boundary for `Driver.cpp` and platform signal handlers that need access to the active debugger. `g_driver` in the implementation points at the live `Driver` for interrupt and resize callbacks.

## Risks

Option state is mutable and centralized, so new options must update both `Options.td`/parsing and this structure consistently. `m_seen_options` is declared but not used in the listed implementation.

## Test and Build Signals

Build signals are clean inclusion with generated option parser users. Runtime signals are coherent option state passed from parsing into startup command generation and signal handlers.

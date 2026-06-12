# Research: sources/llvm-project/lldb/tools/driver/Driver.cpp

## Purpose

`Driver.cpp` implements the `lldb` CLI executable: option parsing, debugger initialization, startup command synthesis, interactive/batch/REPL execution, terminal handling, and signal integration.

## Important APIs and Data Structures

- `LLDBOptTable` uses generated `Options.inc` from `Options.td`.
- `Driver::OptionData` stores file/core/attach/REPL/batch/settings and initial command lists.
- `Driver::ProcessArgs` validates and records CLI options.
- `Driver::MainLoop` configures `SBDebugger`, sources init files, builds startup commands, runs batch commands, REPL, or the command interpreter.
- `main` initializes LLVM/LLDB, installs signal handling, creates `Driver`, terminates `SBDebugger`, and returns the quit status.

## Control Flow

Program startup initializes locale and LLVM, parses options with `LLDBOptTable`, handles help/unknown/missing arguments, initializes `SBDebugger`, sets signal handlers, then scopes a `Driver`. `ProcessArgs` validates files, core files, architecture, script/REPL language, attach mode, wait-for requirements, command-source ordering, and immediate print-only modes. `MainLoop` saves terminal state, connects stdio to the debugger, sources init files, generates commands for target creation or attach, runs them synchronously when present, applies batch/crash-command policy, and optionally enters interactive command interpreter or REPL. POSIX signal handling uses a side `MainLoop` thread to dispatch Ctrl-C, window-size changes, and terminal stop/resume behavior.

## Dependencies

Depends on LLDB SB APIs, LLVM option/tablegen support, LLVM support utilities, `Platform.h` terminal shims, POSIX or Windows signal/terminal facilities, and optional Windows Python runtime setup.

## Integration Points

Primary user-facing entry point for LLDB. It translates CLI options from `Options.td` into SB API operations and command-interpreter input, and cooperates with CMake-generated `Options.inc` plus platform terminal abstractions.

## Risks

Command synthesis must escape arguments correctly or the command interpreter will receive wrong target/run args. Batch mode exit semantics depend on `SBCommandInterpreterRunResult` classification. Signal handling deliberately lets a second Ctrl-C hard-terminate, so changes here affect user recovery. Init-file sourcing policy is subtle because debugger construction happens before options are known.

## Test and Build Signals

Build signals include generated option parser availability, successful `lldb` link, and platform-specific signal/terminal compilation. Runtime signals include `--help`, `--version`, `--python-path`, file/core/attach modes, `--batch`, crash commands, REPL mode, Ctrl-C behavior, SIGWINCH resizing, and terminal restoration after exit.

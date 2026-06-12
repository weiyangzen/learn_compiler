# Research: sources/llvm-project/lldb/tools/lldb-dap/tool/Options.td

## Purpose
Declares the command-line option schema for the native `lldb-dap` tool using LLVM's option TableGen format.

## Important APIs/Data Structures
Defines helper classes `F`, `S`, and `R`, then options including `help`, `version`, Windows `check-python`, `wait-for-debugger`, `connection`, `launch-target`, `comm-file`, `debugger-pid`, `stdio`, `repl-mode`, `pre-init-command`, `no-lldbinit`, `connection-timeout`, `client`, `list-processes`, `platform`, `platform-url`, and remaining args `REM`.

## Control Flow
TableGen turns these declarations into `Options.inc`. `lldb-dap.cpp` constructs an `LLDBDAPOptTable`, parses argv, checks options, and dispatches to help/version, client launch, process listing, run-in-terminal launching, connection server mode, or stdio DAP mode.

## Dependencies
Depends on `llvm/Option/OptParser.td` and the LLVM option parser generator. It is consumed by `tool/CMakeLists.txt` and `lldb-dap.cpp`.

## Integration Points
Option names here must stay consistent with VS Code extension settings/arguments, tests, and user documentation. The `--list-processes`, `--platform`, and `--platform-url` options form a utility path used by extension process-picking workflows.

## Risks
Malformed aliases or option kinds can silently change CLI behavior. Some options are platform-specific in implementation, so exposing them universally can confuse users if validation is only in C++.

## Test/Build Signals
Build signal is successful generation of `Options.inc` via `LLDBDAPOptionsTableGen` and compilation of `lldb-dap.cpp`. Behavioral signals come from CLI smoke tests such as `--help`, `--version`, `--list-processes`, and run-in-terminal tests.

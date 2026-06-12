# Research: sources/llvm-project/lldb/tools/lldb-server/lldb-server.cpp

## Purpose
This is the top-level dispatcher for the `lldb-server` executable.

## Important APIs/Data Structures
Important pieces are `g_debugger_lifetime`, `display_usage`, `main_gdbserver`, `main_platform`, `llgs::Initialize`, `llgs::Terminate`, and `main`.

## Control Flow
`main` initializes LLVM support and bug-report messaging, requires a subcommand, dispatches `g` to gdbserver and `p` to platform with LLGS initialization/termination around the subcommand, prints version for `v`, and otherwise displays usage.

## Dependencies
It depends on `SystemInitializerLLGS`, LLDB version/configuration, `SystemLifetimeManager`, and LLVM init/signal utilities.

## Integration Points
It provides the shared binary entry point for `lldb-server gdbserver`, `lldb-server platform`, and version reporting.

## Risks
Dispatch uses only the first character of the subcommand, so aliases like `g`, `gdbserver`, `p`, `platform`, and `v` are accepted but any other word starting with those letters would also dispatch.

## Test/Build Signals
Signals are `lldb-server` usage output, `lldb-server version`, and successful initialization around both subcommands.

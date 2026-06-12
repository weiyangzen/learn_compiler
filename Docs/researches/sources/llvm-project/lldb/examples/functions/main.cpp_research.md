# Research: sources/llvm-project/lldb/examples/functions/main.cpp

## Purpose
This file implements `lldb-functions`, a standalone LLDB SB API example that loads one or more binaries and prints function signatures discovered from debug information. It can optionally print verbose ranges, canonical types, and only externally visible symbols.

## Important APIs/Data Structures
The `LLDBSentry` RAII class calls `SBDebugger::Initialize` and `SBDebugger::Terminate`. Command-line options are described by `g_long_options` and parsed with `getopt_long_only`; important flags are `--arch`, `--platform`, `--canonical`, `--extern`, and `--verbose`.

The main LLDB APIs are `SBDebugger`, `SBTarget`, `SBModule`, `SBBreakpoint`, `SBBreakpointLocation`, `SBSymbolContext`, `SBFunction`, `SBType`, `SBTypeList`, `SBFileSpec`, and `SBCommandInterpreter`. The code uses a regex breakpoint over a module to enumerate concrete function locations, then queries each location's symbol context.

## Control Flow
`main` initializes LLDB, creates a debugger, parses options, and loops over input executable paths. For each path it creates a target without dependent libraries, finds the executable module, asks LLDB to locate matching debug symbols via `add-dsym --uuid`, and creates a regex breakpoint for all functions in that module. It then iterates over breakpoint locations, skips inlined functions and functions without concrete file addresses, obtains function ranges and types, and formats output.

Formatting has special cases for C++ mangled names and Objective-C method names. For Objective-C methods, it reconstructs method-like signatures by combining selector pieces with `SBTypeList` argument types. For normal functions, it prints return type, name or function-pointer-style spelling, and argument type names.

## Dependencies
The source depends on LLDB SB headers and libraries, POSIX `getopt`, standard C/C++ headers, and platform-specific include paths. On Apple platforms it includes `<LLDB/LLDB.h>`; otherwise it includes individual `LLDB/SB*.h` headers.

## Integration Points
This is a standalone example linked by the adjacent Makefile. It integrates with LLDB's debug-symbol discovery through the command interpreter and with target/module/function metadata through the SB API. It is useful as sample code for external tools that want LLDB's parser and symbol model without launching an inferior.

## Risks
The regex-breakpoint enumeration strategy can be expensive for large modules and may cause LLDB to parse more debug information than necessary. The tool exits if `add-dsym --uuid` fails, so binaries without discoverable dSYM/debug info do not degrade gracefully. Objective-C signature reconstruction assumes selector/name layout and argument counts line up. Some parsed option states, such as `show_usage`, are not used to force help after parsing.

## Test/Build Signals
The adjacent Makefile should build `lldb-functions`. Runtime validation requires running it against a binary with debug info and confirming it prints non-inline function ranges and signatures; `--canonical`, `--extern`, and `--verbose` should visibly change output.

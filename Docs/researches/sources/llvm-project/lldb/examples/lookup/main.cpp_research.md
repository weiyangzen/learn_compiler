# Research: sources/llvm-project/lldb/examples/lookup/main.cpp

## Purpose
This file implements `lldb-lookup`, a command-line LLDB SB API example that loads a binary and symbolicates supplied file addresses. It demonstrates resolving file virtual addresses into section-offset addresses and asking LLDB for symbol context.

## Important APIs/Data Structures
`LLDBSentry` initializes and terminates LLDB. Command-line parsing is driven by `g_long_options` with `--help`, `--verbose`, `--arch`, and `--platform`. Main LLDB API usage includes `SBDebugger`, `SBTarget`, `SBModule`, `SBAddress`, `SBSymbolContext`, `SBStream`, `SBFileSpec`, and `SBError`.

## Control Flow
`main` initializes LLDB, parses options, requires at least a binary and one address, and redirects an `SBStream` to stdout. For each address argument, it parses the value with `strtoull`, creates an LLDB target without dependent libraries, finds the executable module, resolves the file address with `SBModule::ResolveFileAddress`, and prints the section name, offset, and address description. In verbose mode it also prints the full symbol context description.

## Dependencies
The source depends on LLDB SB headers and libraries, POSIX `getopt`, standard C/C++ headers, and platform-specific LLDB include conventions. It assumes file addresses are meaningful for the selected binary and architecture.

## Integration Points
The adjacent Makefile builds this as the `lldb-lookup` executable. The tool is an external LLDB API consumer and can serve as sample code for symbolication-style utilities.

## Risks
The target is recreated for every address, which is simple but inefficient for many addresses. The code does not add dependent libraries, so lookups are scoped to the executable module. Address parsing accepts invalid trailing characters because it does not inspect `strtoull`'s end pointer. Error handling is minimal when the target or module is invalid.

## Test/Build Signals
The build signal is successful creation of `lldb-lookup`. Runtime validation is passing a known file address from a binary and observing a valid section-offset address and summary; verbose mode should produce expanded symbol-context details.

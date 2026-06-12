# Research: sources/llvm-project/lldb/tools/lldb-test/lldb-test.cpp

## Purpose
Implements the `lldb-test` command-line utility, a multi-subcommand harness for exercising LLDB internals from lit and developer tests. It covers breakpoint resolution, object-file dumping, symbol lookup, symbol-table regex matching, IRMemoryMap allocation behavior, and assertion plumbing.

## Important APIs/data structures
The file defines LLVM command-line subcommands in `opts`, helper APIs `createTarget` and `openFile`, symbol actions returning `llvm::Error`, `IRMemoryMapTestState`, and output helpers using `LinePrinter` and `StreamString`. It drives LLDB objects such as `Debugger`, `Target`, `Module`, `SymbolFile`, `BreakpointList`, `SectionList`, `CommandInterpreter`, and `IRMemoryMap`.

## Control flow
Startup installs signal/stack-trace handlers, initializes `SystemLifetimeManager` with `SystemInitializerTest`, creates a `Debugger`, applies several settings, optionally enables logging, then dispatches to the selected subcommand. Each subcommand validates options, creates modules or targets as needed, performs the requested LLDB operation, prints deterministic text, and returns a process status.

## Dependencies
Depends on many LLDB Core, Symbol, Target, Interpreter, Expression, and plugin headers, plus LLVM support libraries for command-line parsing, errors, regex, interval maps, memory buffers, and formatting. The file is not standalone; it assumes LLDB test initialization registers the required plugins.

## Integration points
Integrates with LLDB's test suite as an executable used by textual tests. It is a bridge from command files and object fixtures into internal APIs such as symbol queries, breakpoint commands, object section enumeration, and target-process memory allocation.

## Risks
The broad surface makes option validation important because unsupported flag combinations can otherwise produce misleading test output. Several paths call `exit(1)` rather than propagating errors. IRMemoryMap testing requires a runnable process that can JIT, so failures can reflect platform capabilities rather than pure logic bugs.

## Test/build signals
Build success requires the `lldb-test` tool target to link LLDB internals and plugins. Runtime signals are deterministic stdout/stderr and exit codes consumed by tests; subcommands also depend on target files, command files, and platform support for process launch when testing IR memory maps.

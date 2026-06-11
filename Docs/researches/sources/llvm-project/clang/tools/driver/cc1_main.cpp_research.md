# Research: sources/llvm-project/clang/tools/driver/cc1_main.cpp

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/driver/cc1_main.cpp`
Purpose: entry point for integrated `clang -cc1`, i.e. the main compiler frontend execution path.

Important symbols/configuration: `cc1_main` sets stack limits, initializes targets/PCH container ops, parses `CompilerInvocation`, handles special immediate actions (`--print-supported-cpus`, `--print-supported-extensions`, `--print-enabled-extensions`), creates VFS/diagnostics, installs `LLVMErrorHandler`, executes `ExecuteCompilerInvocation`, and flushes timers/time traces. Helper functions cover target capability printing and stack sizing.

Dependencies/integration: deeply tied to `CompilerInvocation`, `CompilerInstance`, frontend actions, target parsers, timer/time-trace infrastructure, and sandbox control. This is the core in-process frontend invoked either directly or via the driver.

Risks/study notes: there are several early-return paths with their own initialization requirements; changes around diagnostics, VFS, or fatal-error handlers can easily affect crash reporting. `DisableFree` mode intentionally leaks most state after manually destroying the diagnostic client.

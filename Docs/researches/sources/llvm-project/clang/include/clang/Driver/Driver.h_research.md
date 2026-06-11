# Research: sources/llvm-project/clang/include/clang/Driver/Driver.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/Driver.h`
- Purpose: the main Clang driver interface for parsing args, building toolchains/actions/jobs, executing compilations, and emitting diagnostics/reproducers.
- Important symbols: major enums include driver modes, save-temps, bitcode embedding, offload mode, LTO kinds, module header modes, OpenMP runtime kinds, repro levels, and command status. Core APIs include `BuildCompilation`, `ParseArgStrings`, `BuildInputs`, `BuildActions`, `BuildJobs`, `ExecuteCompilation`, `HandleImmediateArgs`, `ConstructPhaseAction`, `BuildJobsForAction`, path lookup helpers, response-file expansion, override-option application, and `makeInputArg`.
- Dependencies/integration: central coordinator over `Compilation`, `ToolChain`, `Action`, `Types`, diagnostics, VFS, option parsing, and command execution.
- Risks: very stateful class with cached toolchains, mode-dependent option visibility, config-file injection, offloading, diagnostics reproduction, and temp-file naming; several behaviors depend on executable name and environment variables.
- Study notes: this header is the top-level map of the driver subsystem. Read it first, then `Compilation.h`, `ToolChain.h`, `Action.h`, and `Job.h`.

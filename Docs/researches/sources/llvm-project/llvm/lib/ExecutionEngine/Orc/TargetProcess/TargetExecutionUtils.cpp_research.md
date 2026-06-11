# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/TargetExecutionUtils.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/TargetExecutionUtils.cpp`
Purpose: small helpers for invoking JITed functions using host calling conventions. `runAsMain` builds a mutable `argv` array from `std::string` inputs and optional program name; `runAsVoidFunction` and `runAsIntFunction` are thin adapters. Dependencies are basic LLVM utilities and `ArrayRef`. Study note: `runAsMain` passes `Args.size() + !!ProgramName` as `argc`, so callers control whether a synthetic argv[0] is present.

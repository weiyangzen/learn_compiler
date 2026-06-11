# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/SystemZ.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/SystemZ.h`
Purpose: declares the SystemZ helper API and a simple `FloatABI` enum. Important API: float ABI, target CPU, and target feature collection. Study note: this is a very thin wrapper; most interesting SystemZ policy is in a few default/diagnostic choices in the implementation.

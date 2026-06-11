# Research: sources/llvm-project/clang/include/clang/Driver/CreateInvocationFromArgs.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/CreateInvocationFromArgs.h`
- Purpose: convenience API for simulating driver processing and producing a `CompilerInvocation` suitable for tools.
- Important symbols: `CreateInvocationOptions` exposes diagnostics sink, VFS override, `RecoverOnError`, `ProbePrecompiled`, and optional `CC1Args` capture; `createInvocation(ArrayRef<const char*>, CreateInvocationOptions)` returns a `CompilerInvocation`.
- Dependencies/integration: spans driver and frontend layers; intended for tooling that wants driver-like option interpretation without executing jobs.
- Risks: explicitly lossy relative to real driver behavior in multi-parse cases; may still do some non-virtualized IO; null return is normal on unrecoverable ambiguity/errors.
- Study notes: this is the lighter-weight counterpart to `CreateASTUnitFromCommandLine`.

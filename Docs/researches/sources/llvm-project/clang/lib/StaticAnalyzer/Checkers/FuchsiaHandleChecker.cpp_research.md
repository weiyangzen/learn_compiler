# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/FuchsiaHandleChecker.cpp

Source group: `group-004992-c806623f046e`
Grouped report: `Docs/researches/groups/group-004992-c806623f046e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/FuchsiaHandleChecker.cpp`
- Purpose and role: path-sensitive lifetime checker for Fuchsia `zx_handle_t` handles, reporting leaks, double releases, use-after-release, and releasing unowned handles.
- Important symbols and dependencies: `HandleState` (`MaybeAllocated`, `Allocated`, `Released`, `Escaped`, `Unowned`) plus optional `ErrorSym`; annotation helpers for `AcquireHandleAttr`, `ReleaseHandleAttr`, `UseHandleAttr`; program-state map `HStateMap`; hooks on pre/post call, dead symbols, pointer escape, and assume; diagnostics use note tags and acquisition-site recovery.
- Risks and study notes: modeling is name/annotation driven (`zx_handle_t`, `zx_status_t`, `"Fuchsia"`/`"FuchsiaUnowned"`); unknown calls conservatively escape by-value handles; `getFuchsiaHandleSymbols` only supports limited pointer/reference depth and structure scanning; `evalAssume` is critical because “maybe allocated” handles are resolved only when status symbols become constrained.

# Research: sources/llvm-project/llvm/include/llvm/Demangle/Demangle.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/Demangle/Demangle.h`
Public demangling API for Itanium, Microsoft, Rust, and D symbol manglings, plus heuristic `demangle()` and `ItaniumPartialDemangler` for AST-backed partial queries. Important configuration is `MSDemangleFlags` and the status enum shared with the C-style demanglers. Dependencies are standard strings/views and `DemangleConfig.h`. Integration-wise this is a standalone library also used by symbolization/presentation code. Risk/study note: returned `char *` buffers are heap-allocated and must be freed by callers.

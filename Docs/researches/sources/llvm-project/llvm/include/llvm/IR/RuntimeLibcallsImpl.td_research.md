# Research: sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcallsImpl.td

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcallsImpl.td`
- Foundational TableGen schema for the previous file. It defines the data model: `RuntimeLibcallPredicate`, `LibcallLoweringPredicate`, `LibcallCallingConv`, abstract `RuntimeLibcall`, concrete `RuntimeLibcallImpl`, grouped `LibcallImpls`/`LibcallsWithCC`, `AvailableIf`, and top-level `SystemRuntimeLibrary`.
- Dependencies are `llvm/TableGen/SetTheory.td` and downstream `.td` users; integration role is to let LLVM generate target-aware libcall tables with per-libcall availability and calling convention metadata. Risk is conceptual rather than algorithmic: almost all semantics are encoded as strings/dags consumed elsewhere, so mistakes here surface later in generated code or selection logic.

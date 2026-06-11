# Research: sources/llvm-project/clang/test/CIR/CodeGen/agg-init-constexpr.cpp

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/agg-init-constexpr.cpp`
Purpose: verifies constant-evaluated aggregate constructor initialization becomes a single constant store in CIR. Symbols/config: `HasVal`, `WithCtor`, `consteval` ctor, `construct()`. Deps/integration: constexpr evaluation, aggregate constant materialization, CIR vs old LLVM lowering. Risks/study notes: CIR emits one record constant store while old codegen scalarizes fields, so parity is semantic not structural.

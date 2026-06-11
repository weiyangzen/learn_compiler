# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/GotoSolver.cpp

Source group: `group-004868-6ae7eaa3046e`
Grouped report: `Docs/researches/groups/group-004868-6ae7eaa3046e_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/GotoSolver.cpp`
- Purpose: resolves symbolic `cir.goto` into `cir.br` and erases now-unneeded `cir.label` ops when they are not referenced by `cir.block_address`.
- Important symbols: local `process(cir::FuncOp)` gathers labels, gotos, and block-address-preserved labels in one walk; `GotoSolverPass::runOnOperation()` applies it function-wise under a `TimeTraceScope`.
- Dependencies/integration: operates on already block-structured CIR functions; `cir::BlockAddressOp` is the reason some labels must remain materialized even after all gotos are rewritten.
- Behavior details: label map is `StringMap<Block *>`; each goto is rewritten at its original location into `cir.br dest`; first op of a block is erased if it is a removable `cir::LabelOp`.
- Risks: the code assumes label names resolve uniquely within the walked function; unresolved goto labels are not checked defensively and would index the map directly; only symbolic goto/label lowering is handled here, not any CFG canonicalization afterward.
- Study notes: intentionally small pass, mostly a bridge from source-like label/goto representation into CFG branches.

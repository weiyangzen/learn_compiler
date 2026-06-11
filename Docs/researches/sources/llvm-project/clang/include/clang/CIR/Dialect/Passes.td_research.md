# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/Passes.td

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/Passes.td`
Purpose: declarative definitions and docs for CIR passes. Important configuration: pass names, summaries/descriptions, constructors, dependent dialects, and `CallConvLowering` options `target` vs `classification-attr`. Dependencies: MLIR pass TableGen base. Integration role: generates pass registration/option parsing and documents intended pipeline ordering, especially `TargetLowering -> CXXABILowering -> CallConvLowering` and EH ABI lowering after CFG flattening. Risks/study notes: the descriptions encode input invariants that are easy to miss in code, e.g. `CallConvLowering` requires prior C++ ABI lowering and a `dlti.dl_spec`; exactly one driver mode option must be set.

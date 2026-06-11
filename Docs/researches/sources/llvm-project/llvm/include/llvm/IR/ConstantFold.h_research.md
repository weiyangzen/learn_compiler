# Research: sources/llvm-project/llvm/include/llvm/IR/ConstantFold.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ConstantFold.h`
- Declares the DataLayout-independent constant folding interface used by IR-level constant creation.
- Functions cover casts, `select`, vector element ops, shuffle, aggregate extract/insert, unary/binary ops, compares, and GEP folding via `ConstantFoldGetElementPtr`.
- The header’s contract is conservative: fold routines may return `nullptr` when they cannot fold a given combination of constant operands/types.
- Integration role: used by `ConstantExpr::get*` and other IR-building paths that want lightweight, target-independent folding without depending on analysis-layer `ConstantFolding.h`.
- Dependencies include `InstrTypes.h`, `ConstantRange` for GEP `inrange`, and generic `ArrayRef`/`Value`/`Type` abstractions.
- Risks/study notes: this interface deliberately excludes target/DataLayout-sensitive folds, so callers needing pointer-size/layout-aware results must use the analysis-side API instead.

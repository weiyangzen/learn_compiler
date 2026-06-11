# Research: sources/llvm-project/llvm/include/llvm/Support/OptimizedStructLayout.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/OptimizedStructLayout.h`
- Purpose: exposes a best-effort struct field layout algorithm that reorders flexible fields and respects fixed offsets/alignment to reduce total size.
- Key symbols: `OptimizedStructLayoutField` with `FlexibleOffset`, `Offset`, `Size`, `Id`, `Scratch`, `Alignment`; exported `performOptimizedStructLayout`.
- Dependencies/integration/risk: depends on `ArrayRef`, `Align`, and `Compiler.h`; this is a public algorithmic API, not just a helper. Risk is explicitly documented ABI instability and non-optimality outside constrained “C-style” cases, so it should not be used for externally stable layout contracts.

# Research: sources/llvm-project/clang/lib/AST/InferAlloc.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/InferAlloc.cpp`
- Purpose: implements heuristics for inferring allocated object type and token metadata from allocation-related expressions.
- Important symbols: `typeContainsPointer`, `inferTypeFromSizeofExpr`, `inferPossibleTypeFromArithSizeofExpr`, `inferPossibleTypeFromVarInitSizeofExpr`, `inferPossibleTypeFromCastExpr`, `infer_alloc::inferPossibleType`, and `infer_alloc::getAllocTokenMetadata`.
- Heuristics/configuration: type inference first scans allocation-call arguments for `sizeof` patterns, including simple arithmetic and variable initializers, then falls back to a surrounding cast result type; metadata generation records a fully qualified canonical type name and whether the type recursively contains pointers.
- Dependencies: uses `ASTContext`, `Expr` subclasses (`UnaryExprOrTypeTraitExpr`, `BinaryOperator`, `DeclRefExpr`, `CallExpr`, `CastExpr`), record/base traversal, `PrintingPolicy`, and `llvm::AllocTokenMetadata`.
- Integration role: supports analyses or tooling that want richer information about allocator calls, likely for diagnostics or allocation instrumentation, without requiring full dataflow reasoning.
- Risks: the inference is explicitly heuristic and ignores later variable reassignment; `uintptr_t` is treated as pointer-like by name alone; incomplete record types cause `getAllocTokenMetadata` to return `nullopt` when no pointer was found, avoiding false negatives but leaving uncertainty unresolved.
- Study notes: distinguish the two outputs: `inferPossibleType` guesses the nominal allocated type from syntax, while `getAllocTokenMetadata` inspects a concrete `QualType` for pointer containment and stable naming.

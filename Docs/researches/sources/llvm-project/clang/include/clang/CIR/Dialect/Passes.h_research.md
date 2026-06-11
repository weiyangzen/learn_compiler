# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/Passes.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/Passes.h`
Purpose: public pass-constructor header for CIR dialect transforms/lowerings. Important symbols: constructors like `createCIRCanonicalizePass`, `createCXXABILoweringPass`, `createCallConvLoweringPass`, overloads needing `clang::ASTContext*`, `populateCIRPreLoweringPasses`, `registerCIRDialectTranslation`, and generated pass registration include. Dependencies: MLIR pass API, Clang `ASTContext` forward decl, generated `Passes.h.inc`. Integration role: stable pass API boundary for drivers/tests/pipelines. Risks/study notes: some passes require AST context, so pipeline builders must choose the right overload; translation registration is separate from pass registration.

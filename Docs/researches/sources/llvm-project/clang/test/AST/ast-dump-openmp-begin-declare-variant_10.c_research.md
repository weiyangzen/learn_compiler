# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_10.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_10.c`
- **Purpose:** Checks that variant specializations preserve or adapt function attributes/storage (`const`/`constexpr`, `static`, `nothrow`, `always_inline`) and that dispatch still selects variants.
- **Important symbols/config:** C and C++ differ via `CONST`; variant match is `implementation = {vendor(llvm)}`. Each base `also_beforeN` gets `OMPDeclareVariantAttr` referencing a variant `also_beforeN[implementation={vendor(llvm)}]`, and calls in `main` become `PseudoObjectExpr`s.
- **Dependencies/integration:** Depends on attribute propagation and OpenMP variant resolution. It also covers ABI-relevant flags like `static inline`, `nothrow`, and always-inline attrs in dumped declarations.
- **Risks/study notes:** Good comparison file for C vs C++ attribute spelling in AST. Watch how C uses explicit attr nodes (`ConstAttr`, `NoThrowAttr`), while C++ bakes some properties into function type/decl spelling.

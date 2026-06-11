# Research: sources/llvm-project/clang/tools/libclang/CXTranslationUnit.h

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXTranslationUnit.h`
- Purpose: defines the opaque libclang translation-unit implementation structs and helper accessors.
- Important symbols/config: `CXTranslationUnitImpl` aggregates `CIndexer`, `ASTUnit`, `CXStringPool`, diagnostics, overridden cursor pool, comment XML converter, parsing options, and original arguments; `cxtu::MakeCXTranslationUnit`, `getASTUnit`, `isASTReadError`, and `CXTUOwner` manage lifetime and validity.
- Dependencies/integration/risk: central shared state for most libclang subsystems. Risk is structural ABI fragility inside the library and many void-pointer side stores (`Diagnostics`, `OverridenCursorsPool`) that require matched implementation knowledge elsewhere.

# Research: sources/llvm-project/clang/tools/libclang/CXString.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXString.cpp`
- Purpose: implements creation, pooling, and disposal of libclang `CXString` and `CXStringSet`.
- Important symbols/config: internal ownership flag enum distinguishes unmanaged, `malloc`-owned, and pooled-buffer strings; `createRef(StringRef)` deliberately duplicates non-empty `StringRef`s to avoid dangling backing storage; `CXStringPool` recycles `CXStringBuf` objects per translation unit.
- Dependencies/integration/risk: depends on `CXTranslationUnit` and `ASTUnit`; used pervasively across the C API. Key risk is ownership confusion at API boundaries; study the contract between `createRef`, `createDup`, pooled buffers, and `clang_disposeString`.

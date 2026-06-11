# Research: sources/llvm-project/clang/test/Sema/attr-ms-forceinline.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-ms-forceinline.cpp`
Purpose: C++ companion to the previous file, adding lambda coverage while keeping the same MS-extension/non-MS split. Important symbols are `lambda_func`, statement calls, and bad argument forms; risk is inconsistent attribute subject handling between ordinary functions, lambdas, and statements in the C++ parser/Sema pipeline.

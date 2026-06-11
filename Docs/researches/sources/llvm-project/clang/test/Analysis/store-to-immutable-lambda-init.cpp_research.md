# Research: sources/llvm-project/clang/test/Analysis/store-to-immutable-lambda-init.cpp

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/store-to-immutable-lambda-init.cpp`
- Purpose: regression test for a lambda-initialization corner case in `StoreToImmutable`; no diagnostics should be produced during `const auto lambda = [](){};`.
- Important config/symbols: runs under C++11/14/17/20; the lone function exists to ensure lambda object construction is not mistaken for a store into immutable memory.
- Dependencies/integration: tied to checker callback shape, especially `checkBind` seeing different AST nodes pre-C++17.
- Risks/study notes: the file documents implementation debt directly: the checker currently compensates for `CXXConstructExpr` vs full declaration context and should simplify once the callback API carries richer statement information.

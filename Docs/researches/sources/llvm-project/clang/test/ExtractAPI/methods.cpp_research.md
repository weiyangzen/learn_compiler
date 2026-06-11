# Research: sources/llvm-project/clang/test/ExtractAPI/methods.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/methods.cpp`
Broad method-shape regression using inline `FileCheck` against labeled SGF output. It exercises private/public/protected access, instance/static/virtual methods, `constexpr`, `const`, `noexcept`, and correct `memberOf` relationships, while checking method-kind identifiers like `c++.method` vs `c++.type.method`. Risk: because it checks many formatting details inline, it is dense but brittle.

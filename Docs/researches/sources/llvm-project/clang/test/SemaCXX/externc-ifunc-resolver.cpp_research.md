# Research: sources/llvm-project/clang/test/SemaCXX/externc-ifunc-resolver.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/externc-ifunc-resolver.cpp`
Purpose: tests `ifunc` resolver name handling inside `extern "C"` when multiple internal C++ functions named `resolve_foo` suppress alias creation. Symbols/config: two `static` resolver functions (`::resolve_foo` and `NS::resolve_foo`), an `ifunc("resolve_foo")` declaration for `foo`, and `FileCheck` fix-it expectations for mangled names. Dependencies/integration: tied to LLVM IR emission and Sema diagnostics on platforms where `ifunc` is supported; the parseable-fixit runs ensure concrete replacement strings stay stable. Risks/study: the `FIXME` calls out confusing current diagnostics; the real invariant is that the user must spell the mangled resolver name, not the source-level C++ identifier.

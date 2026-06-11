# Research: sources/llvm-project/clang/test/SemaCXX/function-redecl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/function-redecl.cpp`
Purpose: broad coverage for function redeclaration mismatches, shadowing, out-of-line definition typo correction, cv/ref/signature mismatches, and friend typo correction in local classes. Symbols/config: namespace `N`, classes `A`, `B`, `Bar`, `Crash`, `TestConst`, namespace `redecl_typo`, struct `CVQualFun`, and many expected typo-correction notes. Dependencies/integration: core Sema regression for declaration matching and diagnostic wording. Risks/study: this is especially relevant for out-of-line definition matching; many tests ensure Clang chooses the right “did you mean” target, not just any near spelling.

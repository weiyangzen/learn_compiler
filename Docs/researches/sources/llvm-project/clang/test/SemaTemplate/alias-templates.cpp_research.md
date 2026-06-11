# Research: sources/llvm-project/clang/test/SemaTemplate/alias-templates.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-templates.cpp`
Comprehensive alias-template feature and regression file spanning nested aliases, deduction, packs, constructor hiding, redeclarations, unresolved dependent expressions, and many historical bugs. Key pieces include `A`/`X::traits` for nested alias plumbing, `PR11848` for inference failures through aliases, `PR14858` for array aliases in function redeclarations, and `resolved_nttp` / `OuterSubstFailure` / `ExtraneousTemplateParameterLists1` for edge-case diagnostics. Integration-wise this is a broad Sema coverage file for alias templates; study it as a catalog of where aliases participate in deduction versus just syntactic substitution.

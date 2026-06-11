# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copy-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copy-clause.cpp`
Purpose: C++ counterpart for compute `copy`, extending coverage to templates, references, NTTPs, and member access. Key symbols are `uses`, `TemplUses`, `NTTP`, and `Inst`; valid cases include dependent arrays and members, while invalid cases assert rejection of unary/constant expressions and non-reference NTTPs. Integration role: checks that C++ template instantiation preserves OpenACC varlist legality. Risk/study: template-dependent acceptance is broader pre-instantiation, so this file is useful for studying where errors are delayed until specialization.

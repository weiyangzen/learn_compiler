# Research: sources/llvm-project/clang/include/clang/Basic/AttrSubjectMatchRules.h

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AttrSubjectMatchRules.h`
- Purpose: declares the enum for attribute subject matching rules, used when checking whether an attribute can apply to a declaration/statement subject.
- Important symbols: `enum SubjectMatchRule`, `getSubjectMatchRuleSpelling(SubjectMatchRule)`, and `using ParsedSubjectMatchRuleSet = llvm::DenseMap<int, SourceRange>`.
- Dependencies/integration: expands `AttrSubMatchRulesList.inc`; stores parsed matches with source ranges for diagnostics. Depends on `llvm::DenseMap` and forward-declared `SourceRange`.
- Risks/study notes: `SubjectMatchRule_Last` is computed by repeated `+1` macro expansion, so correctness depends on include contents and exact macro pattern; the map key type is `int`, not the enum type, so type-safety is intentionally loose.

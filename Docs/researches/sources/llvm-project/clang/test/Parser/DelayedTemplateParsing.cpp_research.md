# Research: sources/llvm-project/clang/test/Parser/DelayedTemplateParsing.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/DelayedTemplateParsing.cpp`
Purpose: extensive coverage for Microsoft delayed template parsing. It mixes late-parsed template members, duplicate definitions, friend functions, deleted templates, dependent nested templates, constexpr instantiations, `diagnose_if`, and several historical PR regressions. Integration role is parser/sema behavior when template bodies are postponed under `-fdelayed-template-parsing`; risk is deferred diagnostics being lost or misattributed.

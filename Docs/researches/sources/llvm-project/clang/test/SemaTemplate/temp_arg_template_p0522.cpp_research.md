# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_template_p0522.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_template_p0522.cpp`
Purpose: `-verify` regression for template-template argument matching after P0522/C++20. Key symbols are matcher shells such as `Ti`, `TPi`, `tT0`, `TInt`, and namespaces covering integer params, packs, dependent non-type params, `auto`/`decltype(auto)`, and specific GH regressions; integration is pure Sema via `%clang_cc1 -std=c++20`. Risks/study: backward-compat pack matching, conversion/narrowing diagnostics for non-type parameters, and multiple `FIXME` comments marking unsettled behavior.

# Research: sources/llvm-project/clang/test/CodeGen/sanitize-numerical-stability-attr.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-numerical-stability-attr.cpp`
Purpose: checks function attribute emission for the numerical stability sanitizer and its suppression via `no_sanitize("numerical")` or ignorelist. Important symbols are `NoNSAN3`, `NSANOk`, templated `TemplateNSANOk`/`TemplateNoNSAN`, and `force_instance`; checks focus on `sanitize_numerical_stability` in function attributes. Dependencies are `-fsanitize=numerical` and ignorelist parsing; integration role is attribute attachment on normal and instantiated template functions. Risk/study notes: template instantiations are explicitly covered because attribute propagation bugs often appear there first.

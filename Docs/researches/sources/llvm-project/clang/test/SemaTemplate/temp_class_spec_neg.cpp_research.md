# Research: sources/llvm-project/clang/test/SemaTemplate/temp_class_spec_neg.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_spec_neg.cpp`
Purpose: negative tests for invalid partial specializations under `[temp.class.spec]`. Symbols include namespace-qualified specialization `N::M::A<T*>`, arithmetic non-deducible patterns (`A<I+5, I*2>`), default arguments on partials, and unusable/non-deducible specializations. Risks/study: this file is about rejecting illegal forms, especially “does not specialize”, “cannot be deduced”, and namespace-placement rules.

# Research: sources/llvm-project/clang/test/SemaTemplate/ext_ms_template_spec.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ext_ms_template_spec.cpp`
Purpose: checks Microsoft-extension acceptance of out-of-enclosing-namespace explicit specializations/partial specializations, including member class and member enum cases. Key symbols are `A::ClassTemplate`, `A::ClassTemplatePartial`, and `A::X<int>::Member*`; integration depends on `-fms-extensions`, with risk in accidentally accepting ISO-invalid forms outside extension mode.

# Research: sources/llvm-project/clang/test/AST/pragma-multiple-attributes.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/pragma-multiple-attributes.cpp`
Generic attribute-list counterpart to the previous file, covering GNU and C++11 attribute spellings. It ensures `#pragma clang attribute` can attach both `DisableSanitizerInstrumentationAttr` and `AnnotateAttr` to globals; risk is partial application of multi-attribute bundles.

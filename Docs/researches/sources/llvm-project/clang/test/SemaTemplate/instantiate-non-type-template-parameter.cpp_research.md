# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-non-type-template-parameter.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-non-type-template-parameter.cpp`
Purpose: positive coverage for ordinary NTTP deduction/use, pointer-to-member NTTPs with cv mismatch, and default enum NTTP propagation through inheritance/copy constructors. Key symbols are `StringSwitch::Case`, `member<test_class,const int,&...>`, and `rdar8980215::X0/X1`; integration is NTTP binding and template copy construction.

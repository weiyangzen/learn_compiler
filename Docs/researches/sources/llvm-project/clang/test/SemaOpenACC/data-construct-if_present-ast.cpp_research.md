# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-if_present-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-if_present-ast.cpp`
- Purpose: AST regression for `if_present` on `host_data`.
- Key symbols/config: `Uses` and templated `TemplUses<T>` declare local `I` and use `#pragma acc host_data use_device(I) if_present`. FileCheck expects `OpenACCHostDataConstruct`, `use_device clause`, and separate `if_present clause` in both pattern and instantiation.
- Integration/risk/study notes: This pins `if_present` as a zero-operand clause valid on `host_data`. The template coverage is mostly serializer/instantiation stability.

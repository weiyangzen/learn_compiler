# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-device_type-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-device_type-ast.cpp`
- Purpose: AST regression for `device_type(...)` and `dtype(...)` attached to a `data` construct.
- Key symbols/config: Single templated `TemplUses` with `#pragma acc data default(none) device_type(host) dtype(multicore)`. FileCheck checks only clause presence/order and replays after implicit instantiation.
- Integration/risk/study notes: Because device-type arguments are identifiers, the test explicitly notes no template transformation is required. This is mainly a clause-presence/order contract for the AST printer.

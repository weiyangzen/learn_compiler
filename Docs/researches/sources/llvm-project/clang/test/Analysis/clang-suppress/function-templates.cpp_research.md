# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/function-templates.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/function-templates.cpp`
Covers suppression rules for function templates and explicit specializations. Important cases are attribute-on-forward-decl, attribute-on-primary, attribute-on-specialization, and variadics; it checks that only the declaration actually analyzed owns suppression, so forward-decl-only attributes do not affect later out-of-line bodies. Risk area is template specialization dispatch: primary and explicit specialization must remain independently suppressible.

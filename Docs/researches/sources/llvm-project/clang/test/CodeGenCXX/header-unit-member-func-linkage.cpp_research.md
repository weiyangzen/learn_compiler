# Research: sources/llvm-project/clang/test/CodeGenCXX/header-unit-member-func-linkage.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/header-unit-member-func-linkage.cpp`
- Purpose: same theme as above, but for ordinary member functions defined in-class inside a header unit.
- Important symbols/config: `foo::getValue()` defined in `foo.h`; importer calls it; check requires `linkonce_odr`.
- Dependencies/integration: C++20 header units and module import codegen.
- Risks/study notes: protects implicit-inline semantics across header-unit boundaries.

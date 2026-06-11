# Research: sources/llvm-project/clang/test/CodeGenCXX/extern-section-attribute.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/extern-section-attribute.cpp`

- Purpose: verifies section attributes on external and defined globals are preserved in emitted IR.
- Important symbols/config: `aa` declared external in `.sdata`, `bb` defined in `.sdata`, and `foo()` referencing both.
- Dependencies/integration: simple attribute-to-IR propagation test.
- Risks/study notes: narrow and stable; mostly useful as a reference for section spelling on globals.

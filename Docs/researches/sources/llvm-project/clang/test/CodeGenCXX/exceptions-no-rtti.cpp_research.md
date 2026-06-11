# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions-no-rtti.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-no-rtti.cpp`

- Purpose: confirms EH still emits required RTTI objects under `-fno-rtti` when exception throwing/catching needs them.
- Important symbols/config: classes `A/B/C/D` in `test1`, throws/catches by value/reference/pointer, and expected `_ZTI*` globals.
- Dependencies/integration: separates user RTTI features from ABI-mandated EH typeinfo emission.
- Risks/study notes: `-fno-rtti` is not “no typeinfo anywhere”; EH still needs type descriptors, typically with hidden/linkonce semantics.

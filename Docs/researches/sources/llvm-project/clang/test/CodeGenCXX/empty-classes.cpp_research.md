# Research: sources/llvm-project/clang/test/CodeGenCXX/empty-classes.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/empty-classes.cpp`

- Purpose: validates layout and codegen around empty bases, empty members, zero-sized arrays, and copy/assignment interactions.
- Important symbols/config: `Empty`, `A/B/C/D`; runtime self-check function `f()` asserts base/member state preservation; namespaces `PR8796`, `rdar20621065`, and `record_layout` cover unions, zero-length arrays, and record-layout crashes.
- Dependencies/integration: exercises empty-base optimization, constructor/copy-assignment lowering, and LLVM type layout generation.
- Risks/study notes: good study case for where empty subobjects must not overwrite adjacent real state. The `rdar20621065::B` type check shows zero-length arrays still affect layout reasoning.

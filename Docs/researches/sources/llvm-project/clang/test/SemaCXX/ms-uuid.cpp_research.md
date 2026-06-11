# Research: sources/llvm-project/clang/test/SemaCXX/ms-uuid.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-uuid.cpp`
- `Purpose / integration`: Extensive test for `uuid`/`__declspec(uuid(...))` merging rules, `__uuidof`, template NTTP use, redeclarations, and constant evaluation of GUID fields.
- `Key points`: `C1`..`C10` cover matching/mismatching UUIDs across declarations and attribute syntaxes; `F1<&__uuidof(C1)>()` proves GUID object usability as NTTP address; `ConstantEvaluation` statically inspects parsed GUID bytes and rejects out-of-bounds access. Integration role spans attribute merging, type metadata, and constexpr support.

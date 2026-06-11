# Research: sources/llvm-project/clang/test/SemaCXX/linkage.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/linkage.cpp`
- `Purpose / integration`: IR-generation regression ensuring linkage/visibility computed in Sema matches later IRGen recomputation for local types, anonymous namespaces, and typedef-for-linkage cases.
- `Key points`: `FileCheck` looks for `linkonce_odr`, `internal`, and symbol spellings from local/anonymous types; namespaces `test0`..`test6` cover methods on typedef’d structs, templates, anonymous-namespace parameter types, C linkage, and static locals in member functions. Study note: this bridges semantic linkage rules into ABI-visible symbol emission.

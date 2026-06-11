# Research: sources/llvm-project/clang/test/CodeGenCXX/merge-functions.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/merge-functions.cpp`
Checks frontend emission under `-fmerge-functions` by using two identical virtual methods `A::f` and `A::g` that should both tail-call the merged implementation symbol. This is primarily about producing merge-friendly IR and confirming the pass can act even when functions are virtual and emitted `linkonce_odr`; risk is missed canonicalization or over-merging of too-simple functions.

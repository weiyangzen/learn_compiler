# Research: sources/llvm-project/clang/test/CodeGenCXX/strict-vtable-pointers-GH67937.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/strict-vtable-pointers-GH67937.cpp`
Windows/MSVC regression under `-fstrict-vtable-pointers` for ctor code involving virtual bases. The checks require storing the vbtable, laundering `%this`, and then calling the base constructors in the right sequence. Its role is narrow but ABI-critical: missing `llvm.launder.invariant.group` here can let optimizers reuse stale dynamic-type assumptions.

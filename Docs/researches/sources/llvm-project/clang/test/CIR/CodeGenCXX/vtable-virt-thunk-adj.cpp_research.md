# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/vtable-virt-thunk-adj.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/vtable-virt-thunk-adj.cpp`
Purpose: tests virtual thunk emission for destructors in a class with virtual bases, specifically adjusting `this` through a vtable-provided offset before dispatching to the real destructor. Important symbols are `_ZTv0_n24_N1CD1Ev` and `_ZTv0_n24_N1CD0Ev`, with vptr load, offset read from `vtable-24`, pointer adjustment, and tail call to `_ZN1CD1Ev` / `_ZN1CD0Ev`; dependencies are virtual thunk ABI rules and destructor variant naming. Integration role: validates CIR’s thunk-body synthesis before LLVM lowering; risk/study note: destructor thunks combine two unstable areas at once: special-member variants and virtual-base `this` adjustment.

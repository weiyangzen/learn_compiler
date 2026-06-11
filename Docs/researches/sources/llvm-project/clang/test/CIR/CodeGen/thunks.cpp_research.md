# Research: sources/llvm-project/clang/test/CIR/CodeGen/thunks.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/thunks.cpp`
Purpose: tests generation of Itanium-style thunks in CIR and LLVM for multiple inheritance, covariant returns, variadic functions, destructors, and trivial/nontrivial return conventions. Important symbols are the namespace-scoped class hierarchies (`Test1`-`Test5`, `CovariantReturn`, `VarargThunk`), vtables `_ZTV*`, and thunks `_ZThn8_*` / `_ZTch0_v0_n32_*`; CIR checks focus on pointer adjustment via `cir.ptr_stride`, delegate calls, and vtable entries pointing at thunk symbols. Dependencies: `-fno-rtti` simplifies vtable output; tests compare CIR, lowered LLVM, and OGCG. Integration role: this is key ABI coverage for virtual dispatch correctness under CIR, especially when `this` or return pointers must be adjusted. Risk/study note: these checks are highly ABI- and mangling-sensitive; even harmless vtable layout print changes can cause large diffs.

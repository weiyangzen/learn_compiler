# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-constant-storage.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-constant-storage.cpp`
- Purpose: checks constant-storage detection for globals with constructors but no effective mutability/destruction, and insertion of `llvm.invariant.start` at `-O1`.
- Important symbols: types `A`, `A2`, `B`, `C`; globals `a`, `a2`, `b`, `c`; init thunks `__cxx_global_var_init*`.
- Dependencies/integration: covers CIR before/after LoweringPrepare, CIR `call_llvm_intrinsic "invariant.start"`, and LLVM/OGCG optimized IR parity.
- Risks/study notes: the discriminator is semantic: mutable member in `B` blocks constant-storage marking, while `constexpr` destructor in `A2` does not. This test is a good map of CIR’s constant-storage policy.

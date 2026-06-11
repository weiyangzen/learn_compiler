# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-address-of.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-address-of.cpp`
- Purpose: minimal C++20 test that `__builtin_addressof` on a local object becomes a plain address store under CIR/LLVM/OGCG.
- Important symbols: `Container`, local `a`, pointer `b`; checks `cir.alloca` for record/pointer locals and `cir.store` of `a`’s address into `b`.
- Dependencies/integration/risk/study notes: this is effectively an aliasing/addressability sanity check for builtin lowering in C++; risk is overcomplicating `addressof` or failing record-pointer typing in CIR.

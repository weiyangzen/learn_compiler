# Research: sources/llvm-project/clang/test/CodeGenSPIRV/spirv-intel.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/spirv-intel.c`
- Purpose: Distinguishes Intel SPIR-V triples from SPIR Intel triples in pointer/address-space lowering.
- Important symbols/config: runs on `spirv{32,64}-intel` and `spir{,64}-intel`; `foo(int*)` and `FnPtrTy` in AS9; `bar` checks null comparison on function pointer.
- Dependencies/integration/risk: Shows target-dependent default address-space policy. Study note: `spirv*-intel` gives special program AS behavior; plain `spir*` does not.

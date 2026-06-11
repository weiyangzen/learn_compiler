# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vftables.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vftables.cpp`
Purpose: checks actual vftable global emission shape with and without RTTI, including dllimport/dllexport/internal-linkage/template cases. Important symbols are the alias-style exported tables `??_7*`/`??_S*`, the private backing constants `[[VTABLE_*]]`, and classes `S/U/V/W/Y<int>`. Integration role: validates that the visible ABI symbol may be an alias to a private constant containing an RTTI slot plus function slots, or a direct one-slot table when RTTI is off; risk is linkage/storage-class regressions, and study should compare `S` vs dllimport `U` vs dllexport `V` and the template instantiation case.

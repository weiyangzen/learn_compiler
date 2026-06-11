# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-this-adjustment.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-this-adjustment.cpp`
Purpose: similar to the previous file, but focused on `this`-adjusting thunks rather than return adjustment, with some direct bitcode checks of calls. Important symbols are `test1`–`test4` plus `pr30293`, where dumped layouts show `this adjustment: -N non-virtual` and IR checks verify adjusted `this` for member calls and inalloca method bodies. Integration role: covers the nonvirtual MI case where a single override serves multiple vfptrs; risk is incorrect static adjustment or accidental thunk omission, and study should pair the dump output with the explicit call-site GEPs in `test4`/`pr30293`.

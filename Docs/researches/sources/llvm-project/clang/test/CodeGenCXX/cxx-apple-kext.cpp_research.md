# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx-apple-kext.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx-apple-kext.cpp`
Tests Apple kext mode differences for RTTI/vtables, hosted/freestanding macros, global destructor registration, and synthesized `_GLOBAL__D_*` destructors. Key class `foo`, global `a`, and `is_hosted/is_freestanding` encode the observable effects; the main risk is accidentally emitting hosted runtime dependencies in kext mode.

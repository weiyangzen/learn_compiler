# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-structors.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-structors.cpp`
Purpose: large constructor/destructor conformance suite for MS ABI, covering deleting/complete dtors, virtual bases, delegating ctors, anonymous-namespace linkage, `__stdcall` normalization, class `operator delete`, and ABI-compat-mode differences. Important symbols are the many named namespaces (`basic`, `constructors`, `dtors`, `operator_delete`, etc.), the checked special entry points like `??_G*`, `??_D*`, vbptr/vfptr stores, and the `CLANG21` vs `CLANG22` divergence for deleting-dtor flags. Integration role: this is a core spec for CodeGenCXX destructor/constructor lowering on Win32/x64; risks are high because small mangling or flag changes break many ABI contracts, and study should separate complete dtor, deleting dtor, scalar/vector delete flags, and virtual-base constructor paths.

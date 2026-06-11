# Research: sources/llvm-project/clang/lib/CodeGen/CGVTT.cpp

Source group: `group-004886-47824fa7995a`
Grouped report: `Docs/researches/groups/group-004886-47824fa7995a_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGVTT.cpp`
- Purpose: emits Itanium C++ VTT globals for classes with virtual bases, plus lookup helpers for sub-VTT and secondary virtual pointer indices.
- Important symbols: `GetAddrOfVTTVTable` selects either the normal vtable or a construction vtable; `CodeGenVTables::EmitVTTDefinition` builds the VTT initializer array; `GetAddrOfVTT` creates the deferred-declaration global; `getSubVTTIndex` and `getSecondaryVirtualPointerIndex` lazily fill caches from `VTTBuilder`.
- Dependencies: `VTTBuilder` and `VTTVTable` from the AST layer describe layout; `CGCXXABI`/`CodeGenModule` provide vtable addresses, mangling, linkage, visibility, COMDAT, data layout, and optional pointer-auth signing for `CXXVTTVTablePointers`.
- Integration role: this is the VTT emission sidecar to normal vtable emission. It reuses `GenerateConstructionVTable` from `CGVTables.cpp` and Itanium vtable address-point data to materialize the exact pointers constructors use during virtual-base construction.
- Risks: address-point lookup is correctness-critical; missing ctor-vtable address points trip asserts. The inrange GEP calculation depends on exact LLVM type layout and 32-bit signed offsets. Pointer authentication changes emitted constants, so ABI mismatches here would be subtle.
- Study notes: follow the data flow `VTTBuilder -> VTTVables/VTTComponents -> address point lookup -> signed/authenticated GEP constants`. Note that `GetAddrOfVTT` also forces vtable creation/deferment first via `getAddrOfVTable`.

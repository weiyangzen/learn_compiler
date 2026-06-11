# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-func-ptrs.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-func-ptrs.cpp`
- Purpose: checks that taking addresses of multiversioned functions and member functions yields resolver/ifunc entrypoints, not a particular clone.
- Important symbols/config: `FuncPtr Free = &foo;`, `MemFuncPtr Member = &S::foo;`, and call to `f(foo, &S::foo)` are the core cases. Linux stores ifunc symbols; Windows stores resolver functions.
- Dependencies/integration: function pointer representation, member-function pointer encoding, and MV callable indirection.
- Risks: ABI-sensitive, especially member-function pointer layout. Study note: address-taking must preserve dispatch semantics, so the public entry is the resolver/ifunc, not `.sse4.2` or default.

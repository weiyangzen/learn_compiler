# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-static-initializers.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-static-initializers.cpp`
Purpose: tests global and local static initialization lowering for MS mode without thread-safe statics, including `selectany`, template statics, inline functions, and numbering/mangling of local statics in unusual scopes. Important symbols are `@llvm.global_ctors`, `??__E*`/`??__F*` initializer/finalizer wrappers, the bitfield guard globals for local statics, and examples like `StaticLocal`, `MultipleStatics`, `getS`, `switch_test*`, and `DynamicDLLImportInitVSMangling`. Integration role: validates constructor registration, COMDAT association, and local-static guard bit packing on Win32; risk is mostly name-generation and guard-layout fragility, and study should track how scope shape changes the mangled static name and whether initialization is eager global-ctor based or guarded on first use.

# Research: sources/llvm-project/clang/lib/AST/ByteCode/Program.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Program.h`
Declares the `Program` container API and its storage model. It exposes global/function/record/descriptor creation and lookup, native pointer interning, a `DeclScope` RAII helper for declaration IDs, and a pool-allocated `Global` wrapper around `Block`.

Important symbols are `createGlobal`, `getOrCreateGlobal`, `getOrCreateDummy`, `createFunction`, `getOrCreateRecord`, `createDescriptor`, `DeclScope`, and the placement-`new` overloads at file end. Dependencies are `Function`, `Pointer`, `PrimType`, `Record`, `Source`, LLVM allocators/maps, and AST forward declarations.

Integration role: this is the program-wide ownership boundary for almost all bytecode metadata. Risks/study notes: pool allocation means ordinary destruction is bypassed, so the custom destructor’s manual cleanup is essential; globals and records are effectively monolithic for the lifetime of the `Program`.

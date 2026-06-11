# Research: sources/llvm-project/clang/lib/AST/ByteCode/Program.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Program.cpp`
Implements the program-wide metadata/store for bytecode execution: native pointer interning, globals, dummy globals, functions, records, and descriptors. The file is where AST declarations/types are lowered into interpreter storage/layout objects.

Important flows are `createGlobalString`, `getOrCreateGlobal`, `getOrCreateDummy`, the redeclaration-aware `createGlobal` path, `getOrCreateRecord`, and recursive `createDescriptor` handling records, arrays, atomics, complex numbers, vectors, and constant matrices. Dependencies include `Context`, `Function`, `Record`, `Pointer`, `Descriptor`, AST declarations, and `StringLiteral`.

Integration role: `Program` is the construction-time hub that the compiler and runtime both depend on. Risks/study notes: size accounting and recursive descriptor creation are easy failure points; `getGlobal(const ValueDecl *VD)` visibly caches a previous-declaration index but still returns `nullopt`, which looks suspicious and is worth checking in callers.

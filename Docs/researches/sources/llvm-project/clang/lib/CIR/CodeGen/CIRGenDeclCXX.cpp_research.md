# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclCXX.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclCXX.cpp`
Purpose: C++-specific declaration support around guarded initialization of static locals and thread-local wrapper/init metadata.

- Important symbols: `emitCXXGuardedInit`, `setGlobalTlsReferences`, `emitCXXGlobalVarDeclInitFunc`.
- `emitCXXGuardedInit` computes the mangled guard variable name through the ABI mangle context, stores it as `StaticLocalGuardAttr` on the `cir::GlobalOp`, and delegates actual init/dtor-region emission to module-level static-local init handling.
- TLS support: `setGlobalTlsReferences` attaches `ThreadLocalGlobalWrapperInitAttr` for general-dynamic TLS in C++, with mangled wrapper/init/guard names on Itanium targets.
- Dependencies: `CIRGenCXXABI`, mangle context implementations, CIR attrs (`StaticLocalGuardAttr`, `ThreadLocalGlobalWrapperInitAttr`).
- Integration role: augments globals emitted by `CIRGenDecl.cpp` with the metadata needed by later passes/lowerings to synthesize guard acquisition and TLS wrapper behavior.
- Risks: several important cases are still NYI or narrowly handled, especially non-Itanium TLS mangling and template/global guarded-init edge cases called out in comments.
- Study notes: this file is small but important; it explains why static-local CIR globals carry guard metadata instead of eagerly emitting full guard logic here.

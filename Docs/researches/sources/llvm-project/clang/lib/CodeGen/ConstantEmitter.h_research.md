# Research: sources/llvm-project/clang/lib/CodeGen/ConstantEmitter.h

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ConstantEmitter.h`
- Purpose: declares `ConstantEmitter`, a helper for producing `llvm::Constant` values and global initializers from AST expressions or `APValue`s, with support for abstract emission and later finalization.
- Important symbols/configuration: tracks emission state via `Abstract`, `InitializedNonAbstract`, `Finalized`, `Failed`, `InConstantContext`, `DestAddressSpace`, and `PlaceholderAddresses`. Main entry points are `tryEmitForInitializer`, `emitForInitializer`, `finalize`, `emitAbstract`, `tryEmitAbstract*`, and pointer-auth-related constant emission via `tryEmitConstantSignedPointer`.
- Dependencies: directly depends on `CodeGenFunction` and `CodeGenModule`; transitively it needs AST constant-evaluation objects such as `Expr`, `APValue`, `VarDecl`, and pointer-auth qualifiers from visible declarations.
- Integration role: bridges front-end constant expressions and LLVM initializer requirements. The abstract/non-abstract split lets code attempt pure constant folding without committing to context-sensitive placeholders until a real global initializer is being built.
- Risks: lifecycle is strict: some emissions require `finalize()`, some can be discarded, and placeholders for “current address” must be anchored and resolved correctly. Misuse could leave unresolved placeholder globals or duplicate context-sensitive artifacts.
- Study notes: pay attention to the comments distinguishing abstract emission from finalized initializer emission. That contract explains why certain context-dependent constructs are deferred and why the class tracks failure/finalization explicitly.

# Research: sources/llvm-project/clang/lib/AST/ByteCode/Compiler.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Compiler.h`
Purpose: Declares the core `Compiler<Emitter>` template that lowers Clang AST nodes into either bytecode (`ByteCodeEmitter`) or immediate evaluation actions (`EvalEmitter`) for the constexpr VM.

Important symbols/configuration: `Compiler<Emitter>` inherits `ConstStmtVisitor` and the emitter; large `Visit*` surface covers expression/statement lowering; `InitLink` models initializer target chains (`This`, `Field`, `Temp`, `Decl`, `Elem`, `RVO`, `InitList`, `DIE`); `VarCreationState` distinguishes success/failure/not-created; `ScopeKind` and RAII scopes (`VariableScope`, `LocalScope`, `InitLinkScope`, `InitStackScope`, `SourceLocScope`, etc.) encode lifetime, cleanup, and control-flow-sensitive state.

Dependencies: Tight coupling to `Context`, `Program`, `Record`, `Descriptor`, `PrimType`, Clang AST classes, and emitter APIs such as label creation, local allocation, destruction emission, and constant emission.

Integration role: This is the front-end of the interpreter pipeline. `Context` creates `Compiler<ByteCodeEmitter>` to compile functions and `Compiler<EvalEmitter>` to walk/evaluate AST directly with the same lowering logic.

Risks: Header exposes a very large and stateful compiler surface; correctness depends on flags like `DiscardResult`, `ToLValue`, `Initializing`, `InitStackActive`, and `VariablesAreConstexprUnknown` being maintained consistently across nested visits. Scope cleanup is RAII-driven, so mismatched control-flow assumptions can easily create lifetime bugs.

Study notes: Focus first on `visit()`, `visitInitializer()`, local allocation APIs, `LabelInfoStack`, and the RAII scope helpers; those explain how AST lowering tracks storage, branches, and destruction.

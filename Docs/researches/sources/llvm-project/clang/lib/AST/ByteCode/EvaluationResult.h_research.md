# Research: sources/llvm-project/clang/lib/AST/ByteCode/EvaluationResult.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/EvaluationResult.h`
Purpose: Declares the movable result wrapper for evaluation runs.

Important symbols/configuration: `ResultKind` has `Empty`, `Invalid`, and `Valid`; result stores `APValue Value`, optional source `DeclTy`, and debug-only `Context *Ctx`; private setters `setSource`, `takeValue`, `setInvalid`, `setValid` are friend-restricted to `EvalEmitter`/`InterpState`. Public API exposes `empty`, `isInvalid`, `toAPValue`, `stealAPValue`, `checkFullyInitialized`, `checkReturnValue`, and `getSourceType`.

Dependencies: Depends on Clang `APValue`, AST `Decl`/`Expr`, and internal `Pointer`, `Context`, `InterpState`, `SourceInfo`.

Integration role: It is the transport object returned from `EvalEmitter` interpretation APIs and consumed by `Context`.

Risks: `Kind == Valid` means “valid but empty,” while a non-empty actual value is represented by leaving `Kind` as `Empty` and storing `Value`; this is unusual and worth remembering when reading call sites.

Study notes: The friend-only mutation pattern explains why most validation occurs inside emitter logic instead of at API consumers.

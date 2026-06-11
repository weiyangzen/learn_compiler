# Research: sources/llvm-project/clang/lib/AST/ByteCode/EvalEmitter.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/EvalEmitter.h`
Purpose: Declares the evaluation emitter interface used by `Compiler`.

Important symbols/configuration: Inherits `SourceMapper`; exposes label type aliases, `PtrCallback`, interpretation APIs, jump/speculation helpers, `createLocal`, source mapping override, parameter map `Params`, per-scope local descriptor lists `Descriptors`, and local storage vector `Locals`. Private state includes `InterpState S`, `EvaluationResult EvalResult`, conversion/initialization flags, pointer callback, current opcode token `OpPC`, and label bookkeeping.

Dependencies: Depends on `EvaluationResult`, `InterpState`, `Record`, `Source`, `Pointer`, and opcode prototypes generated from `Opcodes.inc`.

Integration role: This is the contract `Compiler<Emitter>` relies on when instantiated with `EvalEmitter`; virtual methods like `visitExpr`, `visit`, and `emitBool` are provided by the compiler template itself.

Risks: The class straddles emitted-opcode semantics and AST-driven control flow; bugs can come from mismatches between virtual hooks and opcode helpers. `Descriptors` and `Locals` must stay index-aligned with local offsets emitted by the compiler.

Study notes: The header is useful for understanding what the compiler expects from an emitter backend and what runtime state immediate evaluation keeps.

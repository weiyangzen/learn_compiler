# Research: sources/llvm-project/clang/lib/AST/ByteCode/Context.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Context.h`
Purpose: Declares the public execution context API for constexpr evaluation.

Important symbols/configuration: `Context` owns `ASTContext &Ctx`, shared `InterpStack Stk`, and cached `Program P`; provides evaluation entry points, type classification (`classify`, `canClassify`), function/block creation helpers, `shouldBeGloballyIndexed`, and `EvalID` tracking; `EvalIDScope` is a scoped increment/reset helper.

Dependencies: Exposes interfaces in terms of Clang AST (`Expr`, `VarDecl`, `FunctionDecl`, `BlockExpr`, `APValue`) and internal VM types (`Program`, `Function`, `Record`, `PrimType`).

Integration role: This is the main façade used by higher constexpr evaluation layers. Most other bytecode components depend on it for AST properties, type semantics, eval IDs, and program access.

Risks: `canClassify` is a policy boundary; callers that assume “classifiable” means “safe to treat as primitive” can mis-handle arrays/records/complex/vector types. Shared mutable stack and program state mean reentrancy must preserve invariants.

Study notes: Pair this with `Context.cpp`; the header tells you the stable API surface and which services the rest of the subsystem expects from context.

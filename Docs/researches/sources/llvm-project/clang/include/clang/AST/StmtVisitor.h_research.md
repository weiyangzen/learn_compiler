# Research: sources/llvm-project/clang/include/clang/AST/StmtVisitor.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtVisitor.h`
Purpose: CRTP visitor framework for `Stmt` and `Expr` hierarchies, with opcode-specialized dispatch for unary/binary operators and fallback-to-parent behavior.

Important symbols/configuration:
- `StmtVisitorBase<Ptr, ImplClass, RetTy, ParamTys...>` is the core.
- `Visit(PTR(Stmt) S, ParamTys... P)` first fast-paths `BinaryOperator` and `UnaryOperator` by opcode, then switches on `S->getStmtClass()`.
- `StmtNodes.inc` generates per-node dispatch and parent-fallback methods.
- `StmtVisitor` uses mutable pointers via `std::add_pointer`; `ConstStmtVisitor` preserves constness with `llvm::make_const_ptr`.

Dependencies:
- Pulls in most AST expression/statement family headers, including `StmtSYCL.h`, so new stmt classes become part of visitor dispatch.
- Uses LLVM casting and `llvm_unreachable`.

Integration role:
- Standard extension point for AST consumers such as printers, analyzers, and transforms.
- Opcode-level specialization lets clients implement `VisitBinAdd`, `VisitUnaryMinus`, etc., without re-decoding opcodes.

Risks:
- `Visit` assumes non-null `S`; null handling is caller responsibility.
- `llvm_unreachable("Unknown stmt kind!")` means enum/table drift is a hard failure.
- Adding a new `Stmt` subclass requires `StmtNodes.inc` coverage or visitors will not dispatch correctly.

Study notes:
- The parent-fallback generation is central: implementing only a superclass visit method is enough for many tools.
- The unary/binary pre-switch is an optimization and API convenience, not a separate hierarchy.

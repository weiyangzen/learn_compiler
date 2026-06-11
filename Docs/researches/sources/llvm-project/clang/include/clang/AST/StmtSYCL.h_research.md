# Research: sources/llvm-project/clang/include/clang/AST/StmtSYCL.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtSYCL.h`
Purpose: defines two Clang AST statement nodes for SYCL kernel lowering. `SYCLKernelCallStmt` models the post-sema transformation of a `sycl_kernel_entry_point` body into host-launch plus outlined device body; `UnresolvedSYCLKernelCallStmt` preserves the same concept in dependent/template contexts until instantiation.

Important symbols/configuration:
- `SYCLKernelCallStmt` stores `OriginalStmt` (`CompoundStmt *`), `KernelLaunchStmt` (`Stmt *`), and `OFDecl` (`OutlinedFunctionDecl *`).
- `UnresolvedSYCLKernelCallStmt` stores `OriginalStmt` and `KernelLaunchIdExpr` (`Expr *` for unresolved launch identifier).
- Both provide `getBeginLoc`/`getEndLoc` from `OriginalStmt`, `classof`, and `children()`.

Dependencies:
- Directly depends on `ASTContext`, `Decl.h` for `OutlinedFunctionDecl`, `Stmt.h`, and `SourceLocation`.
- Uses Clang RTTI helpers like `cast`.

Integration role:
- Extends the `Stmt` class hierarchy, so consumers such as visitors, serialization (`ASTStmtReader/Writer` friends), and codegen can recognize SYCL-specific AST nodes.
- `children()` only exposes `OriginalStmt`, so generic AST traversals see the original compound body, not the launch stmt or outlined decl.

Risks:
- Raw pointer ownership/lifetime is external; correctness relies on AST arena allocation and consistent serialization/deserialization.
- Traversal visibility is asymmetric: hidden `KernelLaunchStmt` may be missed by generic walkers unless they special-case this node.
- `CreateEmpty` / `EmptyShell` paths require later field population to avoid null dereferences in location accessors.

Study notes:
- Compare how `SYCLKernelCallStmt` is visited or dumped elsewhere to understand whether host-launch/device-body are intentionally excluded from generic child traversal.
- Track when `UnresolvedSYCLKernelCallStmt` is rewritten during template instantiation.

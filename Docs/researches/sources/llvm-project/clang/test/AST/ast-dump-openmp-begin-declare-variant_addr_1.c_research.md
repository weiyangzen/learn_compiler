# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_addr_1.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_addr_1.c`
- **Purpose:** Similar to `_9.c`, but pushes function designators through another function parameter to confirm pointer-passing suppresses variant dispatch.
- **Important symbols/config:** Helper `test(int (*fd)(void)) { return fd(); }`; `main` passes `also_after`, `also_before`, and their addresses. AST shows only pointer decay / unary `&` into `test`, whose body performs a normal indirect `CallExpr` on `fd`.
- **Dependencies/integration:** Depends on call rewriting happening at direct-call formation time, not when a callee pointer originated from a variant-capable function.
- **Risks/study notes:** Good file to study if you need the precise boundary between direct semantic dispatch and plain C function-pointer behavior.

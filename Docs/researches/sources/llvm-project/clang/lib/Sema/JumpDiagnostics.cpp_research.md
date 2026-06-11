# Research: sources/llvm-project/clang/lib/Sema/JumpDiagnostics.cpp

Source group: `group-004962-3c36e73913d4`
Grouped report: `Docs/researches/groups/group-004962-3c36e73913d4_research.md`

## `sources/llvm-project/clang/lib/Sema/JumpDiagnostics.cpp`

- Purpose: implements `JumpScopeChecker`, the semantic pass that rejects or warns on jumps entering or leaving protected scopes where initialization, destruction, EH cleanup, or structured-region rules would be violated.
- Core data model:
  - `GotoScope` encodes a synthetic scope tree separate from lexical `Scope`, with `ParentScope`, entry diagnostic (`InDiag`), exit diagnostic (`OutDiag`), and source `Loc`.
  - `Scopes` stores the synthetic tree; `LabelAndGotoScopes` maps labels/jumps/statements to scope IDs; `Jumps`, `IndirectJumps`, `IndirectJumpTargets`, and `MustTailStmts` collect deferred checks.
- Important logic:
  - `BuildScopeInformation(...)` walks AST nodes and declarations, creating protected scopes for VLA declarations, cleanups, destructors, ObjC lifetime vars, `if constexpr` / `if consteval`, ObjC/SEH/C++ try regions, statement expressions, OpenMP/OpenACC structured blocks, `defer`, block captures, lifetime-extended temporaries, etc.
  - `GetDiagForGotoScopeDecl` is the key policy function for local declarations; it decides whether a decl creates jump protection and which diagnostics apply.
  - `GetDeepestCommonScope` supports jump analysis by finding the scope LCA.
- Verification passes:
  - `VerifyJumps()` handles direct `goto`, `switch` case-entry, constant-target indirect gotos, and `asm goto`.
  - `VerifyIndirectJumps()` treats indirect/asm jumps more strictly because unknown targets prevent ordered cleanup; it computes trivial reachability with `llvm::BitVector`.
  - `VerifyMustTailStmts()` forbids `[[clang::musttail]]` returns from scopes needing cleanups.
- Diagnostics behavior is language- and mode-sensitive:
  - Microsoft compatibility downgrades some errors to warnings.
  - C++98 / C++ compatibility warnings are split out via `IsCXX98CompatWarning` / `IsCppCompatWarning`.
  - `CHECK_PERMISSIVE` lets the pass tolerate incomplete scope maps after unrecoverable parsing/sema errors.
- Dependencies visible here: broad AST statement/decl classes, `Sema`, AMDGPU predicate checks, ObjC/OpenMP/OpenACC statement nodes, and Clang diagnostic IDs.
- Integration role: called via `Sema::DiagnoseInvalidJumps(Stmt *Body)` after a function body is available; this is the central semantic enforcement point for branch-scope validity.
- Risks:
  - Highly policy-dense and feature-coupled; adding a new statement kind with cleanup or structured control semantics requires updating this walker.
  - Correctness depends on matching every relevant AST form in `BuildScopeInformation`; omissions can silently allow invalid control flow.
  - Diagnostics are subtle because “enter” and “exit” protection differ for direct vs indirect jumps.

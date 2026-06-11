# Research: sources/llvm-project/clang/lib/Sema/SemaStmtAttr.cpp

Source group: `group-004979-b2fa3e740952`
Grouped report: `Docs/researches/groups/group-004979-b2fa3e740952_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaStmtAttr.cpp`

This file handles statement-scoped attributes and pragma-lowered loop hints. It parses statement attributes, validates applicability, builds semantic `Attr` nodes, and checks conflicts/duplication across the attribute set attached to a statement.

Important symbols and flows:
- Main dispatcher: `ProcessStmtAttribute` routes each parsed attribute kind to a handler, checks target support and common attribute feature gating, and falls back to “invalid on statement” diagnostics.
- `ProcessStmtAttributes` accumulates semantic attrs and then runs `CheckForIncompatibleAttributes` plus duplicate `CodeAlignAttr` detection.
- Attribute handlers include:
  - control-flow intent: `handleFallThroughAttr`, `handleLikely`, `handleUnlikely`, `handleCXXAssumeAttr`, `handleMustTailAttr`
  - inlining/call behavior: `handleAlwaysInlineAttr`, `handleNoInlineAttr`, `handleNoMergeAttr`, `handleNoConvergentAttr`
  - loop transforms: `handleLoopHintAttr`, `handleOpenCLUnrollHint`, `handleHLSLLoopHintAttr`, `handleHLSLControlFlowHint`
  - misc: `handleSuppressAttr`, `handleCodeAlignAttr`, `handleMSConstexprAttr`, `handleAtomicAttr`
- `CheckStmtInlineAttr` is reusable logic that scans call expressions in a statement and warns when statement-level inline/noinline conflicts with callee attributes like `always_inline`, `noinline`, or `flatten`.
- `ActOnCXXAssumeAttr` and `BuildCXXAssumeExpr` convert the assumption expression to `bool`, full-expr-check it, and warn on side effects.

Dependencies and integration role:
- Relies on parsed attribute metadata (`ParsedAttr`), semantic `Attr` subclasses, diagnostics, and statement AST types.
- Loop hint handling is tightly tied to how pragmas are represented as synthetic attributes; this is the main Sema-side normalization point before later optimization/codegen phases consume the hints.
- `CallExprFinder` is a lightweight visitor used to validate statement attributes whose effect only makes sense around calls or asm.

Risks and tricky areas:
- Conflict logic for loop hints is nontrivial: state vs numeric forms share categories, and some pairs are legal while others are rejected, especially for unroll/unroll-and-jam.
- Statement-level inline attributes must reconcile with callee-level attributes, but template/pack-expansion cases can re-diagnose due to imperfect call-expression correspondence.
- `CodeAlignAttr` depends on integer constant evaluation and exact power-of-two range checks.
- Target gating matters: unsupported target-specific statement attrs are diagnosed here rather than later.

Study notes:
- The file is mostly dispatch plus validation helpers; the real semantic meaning of most attributes lives elsewhere in later pipeline stages.
- For loop-related work, study `handleLoopHintAttr` and `CheckForIncompatibleAttributes` together; one maps syntax to normalized `LoopHintAttr`, the other enforces compatibility rules.
- For statement attributes affecting expressions, `CallExprFinder` and `BuildCXXAssumeExpr` show the common pattern: validate statement shape first, then attach a semantic attr node.

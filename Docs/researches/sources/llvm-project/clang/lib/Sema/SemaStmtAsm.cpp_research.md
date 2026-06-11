# Research: sources/llvm-project/clang/lib/Sema/SemaStmtAsm.cpp

Source group: `group-004979-b2fa3e740952`
Grouped report: `Docs/researches/groups/group-004979-b2fa3e740952_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaStmtAsm.cpp`

This file performs semantic validation for inline assembly statements. It covers GNU-style extended asm, MS asm, asm-string folding, operand lookup, constraint validation, register/clobber checks, and AST construction for `GCCAsmStmt` and `MSAsmStmt`.

Important symbols and flows:
- GNU asm entry points: `ActOnGCCAsmStmtString` folds asm strings to constant expressions when possible; `ActOnGCCAsmStmt` validates outputs, inputs, clobbers, asm-string operand references, tied operands, and duplicate named operands before building `GCCAsmStmt`.
- MS asm entry point: `ActOnMSAsmStmt` validates operands and builds `MSAsmStmt`; `GetOrCreateMSAsmLabel` manages synthetic/internal label mapping for MS inline asm labels.
- Lvalue repair for GNU extension behavior is localized in `CheckAsmLValue`, `emitAndFixInvalidAsmCastLValue`, and `removeLValueToRValueCast`; this implements compatibility for “noop cast” lvalues.
- Naked-function safety: `CheckNakedParmReference` bans references to parameters or `this` inside asm within `[[naked]]` functions.
- Memory/register constraint helpers: `checkExprMemoryConstraintCompat`, `extractRegisterName`, `getClobberConflictLocation`, `isOperandMentioned`.
- Inline-asm identifier support: `FillInlineAsmIdentifierInfo`, `LookupInlineAsmIdentifier`, `LookupInlineAsmField`, `LookupInlineAsmVarDeclField`.

Dependencies and integration role:
- Strongly depends on `TargetInfo` for constraint parsing/validation, normalized register names, clobber legality, operand sizes, modifier compatibility, and target feature maps.
- Produces semantically checked asm AST nodes consumed later by codegen / backend lowering.
- Integrates with normal Sema expression machinery for placeholder resolution, lvalue conversions, constant evaluation, and complete-type checks.

Risks and tricky areas:
- Target-specific behavior dominates correctness; many validations defer to `TargetInfo`, so backend/target definition changes can alter semantics here.
- Tied operand handling is subtle: it permits some size/domain mismatches if the asm string never mentions the smaller operand, and may rewrite constant inputs with implicit casts.
- GNU compatibility repair mutates expression trees to remove `LValueToRValue` casts; this is intentionally permissive but non-obvious.
- `asm goto` interacts with branch analysis, and unwind clobbers are explicitly rejected with labels.
- MS asm field lookup walks type/field structure manually and depends on complete record layout information.

Study notes:
- The core reading path is `ActOnGCCAsmStmt`: outputs first, then inputs, then clobbers, asm-string analysis, modifier checks, tied operands, clobber conflicts, and duplicate names.
- Separate semantic layers are visible: source-string folding, expression-shape checks, target constraint legality, then final AST creation.
- If studying ABI/toolchain relevance, focus on `TargetInfo::ConstraintInfo` usage and the size/domain rules for tied operands.

# Research: sources/llvm-project/clang/lib/Sema/SemaOpenACCClause.cpp

Source group: `group-004977-dc6438578184`
Grouped report: `Docs/researches/groups/group-004977-dc6438578184_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaOpenACCClause.cpp`

- Purpose: semantic construction and clause-specific validation for OpenACC clauses. `SemaOpenACC::ActOnClause` is the main entry point and dispatches to `SemaOpenACCClauseVisitor`.
- Important symbols:
  - `checkValidAfterDeviceType`: enforces which clauses may appear after a `device_type` clause, keyed by directive kind.
  - `SemaOpenACCClauseVisitor`: per-clause builder/validator; runs generic duplicate/exclusive checks, then clause-specific checks, then constructs AST clause nodes.
  - `DisallowSinceLastDeviceType`: reusable rule engine for conflicts across `device_type` regions, including architecture overlap handling.
  - `CheckModifierList`: validates data-clause modifiers like `always`, `readonly`, `zero`, `capture`.
  - `CheckGangExpr`, `CheckGangClause`, `CheckReductionClause`, `CheckDeclareClause`, `CheckLinkClauseVarList`: nontrivial helpers exposed as `SemaOpenACC` members because multiple clause visitors need them.
  - `areVarsEqual`: semantic-ish equality for reduction variables across nested clauses.
- Dependencies/configuration:
  - Depends heavily on `clang/AST/OpenACCClause.h` clause node types and `clang/Basic/OpenACCKinds.h` enums/helpers such as `isOpenACCComputeDirectiveKind`.
  - Uses parser-populated `OpenACCParsedClause` state: var lists, integer expressions, modifiers, `device_type` architectures, bind payloads, etc.
  - Relies on active semantic context stored in `SemaOpenACC` such as `ActiveComputeConstructInfo`, nested loop clause locations, `ActiveReductionClauses`, and `DeclareVarReferences`.
- Integration role:
  - Converts parsed clause payloads into AST `OpenACCClause` nodes only after semantic normalization and filtering.
  - Encodes many OpenACC 3.3 spec restrictions locally, especially cross-clause interactions on loop/compute/declare/routine constructs.
  - Supplies validated constant expressions (`ConstantExpr`) for things like `collapse`, `tile`, and some `gang` forms.
- Risks:
  - This file mixes AST creation, directive-state bookkeeping assumptions, and standards logic; changes can easily introduce inconsistent behavior between related clauses.
  - Several rules are intentionally approximate because full scope/use/reachability analysis is unavailable in Sema; comments call this out for reduction and declare semantics.
  - `device_type` conflict logic depends on identifier comparisons plus special alias handling (`acc_device_nvidia` vs `nvidia`); drift from other frontends/spec updates is possible.
  - Some diagnostics continue after error to preserve later checks, so downstream code must tolerate partially filtered clause data.
- Study notes:
  - Start from `ActOnClause`, then `Visit`, then the specific `Visit*Clause` of interest.
  - The `gang`/`worker`/`vector`/`seq` family has the densest interaction rules; the helper split by compute kind (`Parallel`, `Kernels`, `Serial`, `Routine`) is the key structure.
  - `declare` semantics are enforced by declaration-context comparison, not full lexical scope analysis; treat those checks as pragmatic approximations rather than full semantic proofs.
  - Reduction support currently accepts scalar types and composites/arrays whose members/elements are scalar-like, with nested-clause operator consistency checking.

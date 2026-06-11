# Research: sources/llvm-project/clang/lib/Sema/Scope.cpp

Source group: `group-004962-3c36e73913d4`
Grouped report: `Docs/researches/groups/group-004962-3c36e73913d4_research.md`

## `sources/llvm-project/clang/lib/Sema/Scope.cpp`

- Purpose: implements `Scope`, Clang’s lexical-scope record used during parsing/sema for control-flow context, declaration visibility, mangling numbering, and NRVO tracking.
- Central routine: `Scope::setFlags(Scope *parent, unsigned flags)`.
  - Initializes parent links (`AnyParent`, `FnParent`, `BlockParent`, `TemplateParamParent`, `DeclParent`).
  - Propagates or clears control-flow parents (`BreakParent`, `ContinueParent`) depending on whether a nested function scope is entered.
  - Updates depth/prototype depth and OpenMP-related inherited flags.
  - Maintains Microsoft mangling counters for declaration-containing scopes.
- Other lifecycle methods:
  - `Init` resets mutable per-scope state (`DeclsInScope`, `UsingDirectives`, `Entity`, `ErrorTrap`, labels, `NRVO`).
  - `containedInPrototypeScope` walks parents to test prototype nesting.
  - `EnterLoopBody`, `EnterSwitchBody`, `LeaveLoopBody` mutate break/continue semantics dynamically for compound loop/switch bodies.
- NRVO handling:
  - `updateNRVOCandidate` clears competing return slots in this and enclosing scopes until an entity boundary, then records whether `VD` can still occupy a return slot.
  - `applyNRVO` marks the candidate variable and propagates candidate/null-state upward when the current scope is not an entity boundary.
- Debugging support:
  - `dump` / `dumpImpl` print scope flags, parent, depth, mangling numbers, entity, and NRVO state.
  - `dumpImpl` includes the visible flag-to-name mapping for many scope kinds, including OpenMP/OpenACC/SEH/lambda/friend/type-alias flags.
- Dependencies visible here: `clang::Decl`, `llvm::raw_ostream`, and `Scope` flag definitions from the header.
- Integration role: `Scope` is parser/sema runtime state, distinct from AST scopes; it drives control-statement validity, name lookup context, and ABI-relevant MS mangling numbering.
- Risks:
  - `setFlags` is high-impact and stateful; incorrect propagation of parents or flags can break unrelated behaviors.
  - NRVO logic is subtle because it propagates both a candidate and an explicit “not allowed” state.
  - The dump flag table is manual and easy to let drift from enum definitions.

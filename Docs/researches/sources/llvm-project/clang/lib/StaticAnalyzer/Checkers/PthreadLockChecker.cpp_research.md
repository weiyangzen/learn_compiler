# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PthreadLockChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PthreadLockChecker.cpp`
- Purpose: shared lock-state checker for pthread, XNU, Fuchsia, and C11-style locks, covering double lock/unlock, destroy misuse, re-init misuse, and lock-order reversal.
- Important state: `LockMap` tracks `LockState`; `LockSet` is a stack of acquisition order; `DestroyRetVal` stores unresolved destroy return symbols for APIs where success/failure must be checked later.
- Important configuration: one implementation backs multiple checkers via `ChecksEnabled[]` and checker-kind registration macros.
- Key symbols: callback maps (`PThreadCallbacks`, `FuchsiaCallbacks`, `C11Callbacks`), `AcquireLockAux()`, `ReleaseLockAux()`, `DestroyLockAux()`, `resolvePossiblyDestroyedMutex()`, `checkRegionChanges()`.
- Integration role: `checkPostCall` dispatches to modeled APIs by `CallDescription`; state is cleaned on dead symbols and invalidated regions; reports are checker-kind-specific.
- Risks: API coverage is partial and heavily name/arity based; several TODOs note missing modeled functions and incomplete lock-stack invalidation; library-call invalidation uses heuristics to preserve lock state unless explicitly passed.
- Study notes: pthread destroy handling is nuanced: it enters a temporary “possibly destroyed” state until the return value becomes constrained or dies.

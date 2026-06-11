# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MacOSXAPIChecker.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MacOSXAPIChecker.cpp`
- Purpose: small Apple API misuse checker currently focused on improper `dispatch_once`/`dispatch_once_f` predicate storage.
- Important symbols: `BT_dispatchOnce`; `getParentIvarRegion` climbs super-regions to find enclosing Objective-C ivars; `CheckDispatchOnce` inspects the first argument’s memory region and diagnoses stack, heap, local/block, or ivar-backed transient predicate storage; `checkPreStmt` dispatches by callee name through `llvm::StringSwitch`.
- Dependencies: AST attrs, analyzer pre-call checking/reporting APIs, memory-region hierarchy, and LLVM string formatting utilities.
- Integration role: acts as a lightweight front-end API checker registered as `MacOSXAPIChecker`; it emits a single report type in pre-statement analysis.
- Risks: only direct callee names in the hard-coded switch are checked; behavior around macro wrappers is handled only for leading underscore trimming; unknown-space regions are sometimes ignored to avoid false positives, so some real issues may be skipped.
- Study notes: globals and static locals are intentionally exempt; diagnostics attempt to tailor wording and suggest `static` when the predicate is a local variable, which makes this checker more user-guidance-oriented than stateful.

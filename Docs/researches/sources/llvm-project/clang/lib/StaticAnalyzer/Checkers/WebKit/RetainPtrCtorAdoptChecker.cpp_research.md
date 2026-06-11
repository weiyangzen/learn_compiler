# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RetainPtrCtorAdoptChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RetainPtrCtorAdoptChecker.cpp`
- Purpose: enforces correct ownership-transfer usage around `RetainPtr`, `adoptNS`/`adoptCF`/OS-object adopters, create/copy APIs, and ARC-sensitive retain semantics.
- Important symbols: `RetainPtrCtorAdoptChecker`, `RetainSummaryManager Summaries`, `CreateOrCopyOutArguments`, `CreateOrCopyFnCall`, `checkAdoptCall`, `checkCreateOrCopyFunction`, `checkBridgingRelease`, `isOwned`, `reportUseAfterFree`, `reportLeak`.
- Dependencies: Cocoa conventions, `RetainSummaryManager`, `RetainTypeChecker`, `ASTUtils::isAllocInit`, `PtrTypesSemantics`.
- Integration role: TU-wide AST pass tracking which expressions already represent +1 results or out-parameters, then reporting when adoption consumes +0 values or when +1 values leak via direct use or `RetainPtr` construction.
- Risks: ownership classification is intentionally heuristic and expression-driven; many paths are name-based (`Create`/`Copy`, adopt function names, cast helpers); state is stored in mutable sets during a single checker run, so traversal order matters for duplicate suppression.
- Study notes: under ARC, some patterns are accepted or conditionally diagnosed differently; create/copy returns are tracked both from summary effects and simple substring matching on function names.

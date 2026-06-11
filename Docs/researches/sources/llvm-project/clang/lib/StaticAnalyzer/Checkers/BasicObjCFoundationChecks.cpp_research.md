# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BasicObjCFoundationChecks.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BasicObjCFoundationChecks.cpp`
- Purpose: bundles multiple Objective-C / Apple Foundation checkers and lightweight models in one translation unit.
- Important symbols/configuration: `findKnownClass()` classifies Foundation types; implemented checkers include `NilArgChecker`, `CFNumberChecker`, `CFRetainReleaseChecker`, `ClassReleaseChecker`, `VariadicMethodTypeChecker`, `ObjCLoopChecker`, and `ObjCNonNilReturnValueChecker`.
- Dependencies: Objective-C AST nodes, Cocoa conventions/selectors, analyzer bug reporting/state traits, call descriptions, CoreFoundation helpers, event dispatch for implicit null deref.
- Integration role: combines API misuse diagnostics with state modeling for ObjC collections and selected return-value nonnull assumptions.
- Risks: behavior is heavily heuristic and selector/class-name based; there are explicit caveats around protocol methods, `init` handling, and immutable-receiver assumptions; false positives/negatives depend on static type information.
- Study notes: `ObjCLoopChecker` maintains per-container count/non-empty state maps to refine `for (... in collection)` paths, while `ObjCNonNilReturnValueChecker` adds useful non-null assumptions for literals, `NSNull`, array element fetches, and some inlined `init` calls.

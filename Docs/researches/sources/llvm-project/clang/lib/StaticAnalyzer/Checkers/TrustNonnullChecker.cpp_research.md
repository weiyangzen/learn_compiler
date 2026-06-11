# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TrustNonnullChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TrustNonnullChecker.cpp`
- Purpose: adds trusted nullability assumptions from system APIs and selected Foundation dictionary semantics.
- Important symbols/configuration: `NonNullImplicationMap`, `NullImplicationMap`, selector cache for `NSDictionary`/`NSMutableDictionary` keyed subscripting and setter methods, `ComplexityThreshold`.
- Dependencies: nullability annotations, Objective-C message modeling, `eval::Assume`, symbol graph traversal, `interfaceHasSuperclass`.
- Integration role: on trusted system-header calls, constrains `_Nonnull` returns non-null; on dictionary reads/writes, records implications between key and returned object or constrains keys non-null for setters; drops dead implication entries.
- Risks: only trusts system headers and non-protocol ObjC methods. Implication propagation is limited to symbol complexity <= 10 and only one-step recorded mappings.
- Study notes: the semantic inversion in `addImplication` is easy to misread; it uses separate maps for `(A != 0) => (B != 0)` and `(A == 0) => (B == 0)`.

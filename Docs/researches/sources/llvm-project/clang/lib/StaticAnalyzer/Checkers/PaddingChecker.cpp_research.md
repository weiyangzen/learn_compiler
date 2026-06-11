# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PaddingChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PaddingChecker.cpp`
- Purpose: AST checker for excessive struct/class padding and for arrays amplifying that padding.
- Important configuration: checker option `AllowedPad` sets minimum excess padding threshold; negative values are rejected at registration.
- Key symbols: `visitRecord()`, `visitVariable()`, `shouldSkipDecl()`, `calculateBaselinePad()`, `calculateOptimalPad()`, `reportRecord()`.
- Integration role: traverses the full translation unit with a custom recursive visitor so template instantiations and implicit code are included, unlike default checker entrypoints.
- Risks: many cases are deliberately skipped: unions, most inheritance, virtual bases, dependent types, bitfields, incomplete arrays, tricky tail-padding situations. The “optimal” layout is heuristic, not exact global optimum.
- Study notes: the optimization heuristic sorts fields by alignment then size and simulates greedy placement; reports include a suggested field order and special text for template instantiations.

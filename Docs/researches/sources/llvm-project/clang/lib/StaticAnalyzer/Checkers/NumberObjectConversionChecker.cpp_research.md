# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NumberObjectConversionChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NumberObjectConversionChecker.cpp`
- Purpose: AST-only checker for suspicious conversion/comparison of number-like objects (`NSNumber`, `OSBoolean`, `OSNumber`, `CFNumberRef`, `CFBooleanRef`) as primitive integers/bools instead of extracting payload values.
- Important configuration: checker option `Pedantic` enables more aggressive patterns like branch conditions, `!obj`, conditional operators, and some `== 0` style checks.
- Key symbols: `NumberObjectConversionChecker::checkASTCodeBody()`, `Callback::run()`, extensive AST matchers that classify object source kind, target scalar kind, comparison vs conversion, and macro/constant-zero contexts.
- Integration role: runs over AST bodies only, emits `EmitBasicReport` diagnostics without path sensitivity.
- Risks: matcher-based approach is intentionally broad and depends on hardcoded class/type names; macro handling is heuristic (`NULL`, `nil`, `YES`, `NO`); suggested APIs are generic in some cases.
- Study notes: message text adapts to C vs C++ vs ObjC source object kinds and to integer vs boolean conversion targets.

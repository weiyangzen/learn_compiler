# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCAutoreleaseWriteChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCAutoreleaseWriteChecker.cpp`
- Purpose: AST checker for writes or captures of `__autoreleasing` out-parameters inside blocks or autorelease pools that may outlive the referenced object incorrectly.
- Important configuration/data: hardcoded selector and function name lists for APIs known to run blocks under autorelease pools, plus explicit `@autoreleasepool` handling.
- Key symbols: matcher binds `problematicwrite`, `capturedbind`, `parambind`, `isautoreleasepoolbind`; `emitDiagnostics()` customizes message for write vs capture and function vs method.
- Integration role: AST-body analysis only; matches methods/functions/blocks with double-pointer ObjC out-params and scans for dangerous use sites.
- Risks: selector/function allowlists are incomplete by construction; only `OCL_Autoreleasing` pointee lifetime triggers a report; captures without later writes are still treated as risky.
- Study notes: the checker prefers diagnosing the concrete write, but falls back to capture if that is the only matched misuse.

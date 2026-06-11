# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DeadStoresChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DeadStoresChecker.cpp`
- Purpose: AST/CFG-based dead-store analysis using liveness, with special handling for dead initializations, nested assignments, and some defensive-programming patterns.
- Important symbols: `EHCodeVisitor` marks vars referenced in exception-handling code; `ReachableCode` filters unreachable CFG blocks; `DeadStoreObs` is a `LiveVariables::Observer` implementing the reporting logic; checker options are `ShowFixIts` and `WarnForDeadNestedAssignments`.
- Dependencies: `LiveVariables`, `ParentMap`, `Lexer` for fix-it source ranges, `DynamicRecursiveASTVisitor`, CFG traversal, and analyzer reporting APIs.
- Integration role: `checkASTCodeBody()` skips template instantiations, computes escaped locals (`FindEscaped` via address-taken or lambda ref-capture), then runs observer callbacks over all CFG blocks from `LiveVariables`.
- Risks: intentionally suppresses many cases: macros, references, nulling pointers, self-assignment, constant initializations, globals/consts/parameters in some init cases, EH-referenced variables, unreachable blocks, and DriverKit IIG-generated files. This reduces false positives but leaves blind spots.
- Study notes: `DeadInit`, `DeadIncrement`, `Enclosing`, and `Standard` produce different bug texts; fix-its only remove initializer syntax when the init has no side effects.

# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnconditionalVAArgChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnconditionalVAArgChecker.cpp`
- Purpose: reports variadic functions whose execution path from function entry unconditionally reaches `va_arg()`.
- Important symbols/configuration: `HasUnconditionalPath` state trait storing a `FunctionDecl *`, callbacks for begin/end function, branch conditions, and `PreStmt<VAArgExpr>`.
- Dependencies: function/variadic metadata, `BasicBugReport`, `formatv`.
- Integration role: marks variadic functions as being on an unconditional path until any branch condition is evaluated; a reached `va_arg` on that path produces a non-path-sensitive warning.
- Risks: intentionally only partially path-sensitive. Any branch resets tracking, even if current state makes one side impossible. Nested/inlined variadic calls can overwrite outer tracking.
- Study notes: the checker diagnoses API design/contract issues, not runtime state misuse of a concrete `va_list`.

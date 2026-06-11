# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/BuiltinCheckerRegistration.h

Source group: `group-004813-bbe879d209fe`
Grouped report: `Docs/researches/groups/group-004813-bbe879d209fe_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/BuiltinCheckerRegistration.h`
- Purpose: declares registration predicates/functions for built-in Static Analyzer checkers generated from TableGen metadata.
- Important symbols: defines `GET_CHECKERS`, includes `clang/StaticAnalyzer/Checkers/Checkers.inc`, and expands `CHECKER(...)` into `register<Class>` and `shouldRegister<Class>` declarations.
- Dependencies: depends on generated `Checkers.inc` and `CommonBugCategories.h`.
- Integration role: this is the C++ declaration surface between TableGen-emitted checker inventories and the checker-manager implementation.
- Risks: generated-header coupling is strong; mismatches between `Checkers.inc` shape and this macro contract would break registration compilation.
- Study notes: this header is almost entirely a macro gateway; the real checker inventory lives in `.td` inputs.

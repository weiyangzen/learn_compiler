# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnValueChecker.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnValueChecker.cpp`
- Purpose: models a Clang/LLVM-specific convention where certain parser/error-reporting methods always return `true`, reducing false positives from generic boolean-return assumptions.
- Important symbols: `ReturnValueChecker`, `Methods` (`CallDescriptionSet`) listing known always-true methods, `checkPostCall()` forcing the return value into the true branch when possible.
- Dependencies: depends on `CallDescription` matching and note tags; no custom bug reports are emitted.
- Integration role: hidden modeling checker only. It nudges symbolic execution rather than surfacing end-user diagnostics.
- Risks: list-driven and codebase-specific; stale entries or missing methods directly affect precision. The false-return path is only annotated with a note, not treated as an error.
- Study notes: this is a good example of using the analyzer to encode project conventions rather than language/library semantics.

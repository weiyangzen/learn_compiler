# Research: sources/llvm-project/clang/test/Analysis/return-value-guaranteed.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/return-value-guaranteed.cpp`
Purpose: validates `apiModeling.llvm.ReturnValue`, which models certain LLVM APIs (here `MCAsmParser::Error()`) as guaranteed-return-value conventions even when bodies are opaque. This prevents false positives caused by missing knowledge that `Error()` returns `true`.

Important symbols/configuration: in `test_normal`, `parseFoo` either returns `MCAsmParser::Error()` or initializes `F.Field = 0`; `parseFile` then safely reasons about `F.Field` after a false return and eventually triggers a deliberate division-by-zero for path notes. `test_break` provides a body that returns `false`, and the analyzer must emit a note that the convention was broken.

Dependencies/integration role: depends on `core` plus `apiModeling.llvm.ReturnValue` and text diagnostics. It is checker-specific API modeling for LLVM code patterns.

Risks/study notes: the value of this checker is precision, not safety by itself. The most important case is `test_break`, which ensures the model does not blindly override visible function bodies.

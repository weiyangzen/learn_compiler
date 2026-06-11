# Research: sources/llvm-project/clang/test/CodeGenCXX/macro-prefix-map-lambda.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/macro-prefix-map-lambda.cpp`
- Purpose: ensures `-fmacro-prefix-map` rewrites source paths embedded inside `__PRETTY_FUNCTION__` strings for lambda-containing templates.
- Important symbols/config: template `lambdatest`, `main()` passing `[](){}`.
- Dependencies/integration: Itanium ABI triple; check inspects the string global for mapped path text.
- Risks/study notes: developer-experience/build-reproducibility test; path rewriting must flow through pretty-function formatting.

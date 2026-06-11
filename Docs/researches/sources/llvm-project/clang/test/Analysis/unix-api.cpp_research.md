# Research: sources/llvm-project/clang/test/Analysis/unix-api.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unix-api.cpp`
- `Purpose:` C++ name-lookup version of the Unix API checks.
- `Key symbols/config:` Global `::open` should be treated as POSIX `open`, while `MyNameSpace::open` and `MyClass::open` must not trigger UnixAPI warnings.
- `Dependencies/integration:` Exercises namespace qualification, `using namespace`, and class-member resolution.
- `Risks/study notes:` Guards against false positives from any function merely named `open`.

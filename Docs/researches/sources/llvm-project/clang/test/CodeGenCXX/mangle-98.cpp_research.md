# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-98.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-98.cpp`
- Purpose: verifies C++98 mangling of boolean non-type template arguments, including integral-to-bool conversion.
- Important symbols/config: `S3<bool>`, overloads `f(S3<true>)`, `f(S3<false>)`, `f2(S3<100>)`.
- Dependencies/integration: Darwin x86_64, `-std=c++98`.
- Risks/study notes: ABI symbol naming test for old-language-mode behavior.

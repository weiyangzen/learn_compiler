# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-exception-spec.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-exception-spec.cpp`
- Purpose: checks mangling of function pointer types with dynamic/noexcept exception specifications across C++11 and C++17 rules.
- Important symbols/config: functions `a`..`e`, templates `f`, `g`, `h`, `i`.
- Dependencies/integration: Darwin x86_64 with `-Wno-dynamic-exception-spec`; `PDo` encodings appear only in newer mode.
- Risks/study notes: ABI-compatibility sensitive; comments also document known wrong C++11 manglings for one case.

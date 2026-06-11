# Research: sources/llvm-project/clang/test/Driver/compilation_database.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/compilation_database.c`
- Purpose: tests `-MJ` compilation database emission, including multiple source-language invocations and syntax-only behavior.
- Important symbols/config: JSON fragments checked for `directory`, `file`, optional `output`, and `arguments`; error path checks opening a nonexistent output file.
- Dependencies/integration: depends on `-MJ -` streaming JSON to stderr/stdout path captured by `FileCheck`.
- Risks/study notes: output ordering and exact JSON field presence matter; syntax-only path is notable because it omits `"output"` and `-o`.

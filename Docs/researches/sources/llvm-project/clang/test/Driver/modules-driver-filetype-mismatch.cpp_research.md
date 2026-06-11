# Research: sources/llvm-project/clang/test/Driver/modules-driver-filetype-mismatch.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-filetype-mismatch.cpp`
- Purpose: enforces that module declarations only appear in inputs typed as C++ modules.
- Important configuration: source declares `export module M;` but is compiled as `-x c++`; driver should reject and suggest `.cppm` or `-x c++module`.
- Dependencies/integration: catches mismatch before normal compile flow.
- Risks/study notes: this is a file-typing rule, not a language-parse rule.

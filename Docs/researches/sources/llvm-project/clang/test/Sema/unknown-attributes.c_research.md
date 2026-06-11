# Research: sources/llvm-project/clang/test/Sema/unknown-attributes.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/unknown-attributes.c`
- Purpose: verifies typo suggestions for unknown standard/GNU-style attributes in C and C++.
- Important symbols/configuration: misspellings like `gmu::deprected`, `gnu::deprected`, bare `[[deprected]]`, and `[[using gnu : deprected]]`.
- Dependencies/integration: separate C/C++ expectations because `using` attribute-namespace syntax parses differently.
- Risks/study notes: diagnostic-quality test; suggestions should be specific without misparsing attribute namespaces.

# Research: sources/llvm-project/clang/test/Lexer/raw-string-ext.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/raw-string-ext.c`
- Purpose/integration: option-matrix test for raw string literals in C and C++, covering GNU C extensions, `-fraw-string-literals`, `-fno-raw-string-literals`, and standard-enabled C++11 behavior.
- Risks/study notes: important distinction is that C++11+ cannot disable standard raw strings, while C mode can opt in/out; also checks driver warnings for ignored flags.

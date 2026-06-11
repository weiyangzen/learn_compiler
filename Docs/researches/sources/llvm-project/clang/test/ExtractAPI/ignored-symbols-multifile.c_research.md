# Research: sources/llvm-project/clang/test/ExtractAPI/ignored-symbols-multifile.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/ignored-symbols-multifile.c`
Tests `--extract-api-ignores` with multiple ignore-list files. The visible contract is simple: ignored macros and typedefs from all three lists must not appear in emitted output, while `NonIgnored` must survive; integration is `%clang_cc1 -extract-api ... -o - | FileCheck`. Risk: parsing of multiple comma-separated ignore files and whitespace handling is the behavior under test, not symbol graph structure.

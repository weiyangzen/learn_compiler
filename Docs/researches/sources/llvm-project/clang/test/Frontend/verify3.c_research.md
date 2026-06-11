# Research: sources/llvm-project/clang/test/Frontend/verify3.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/verify3.c`
Purpose: regression suite for `expected-no-diagnostics` misuse and absence. It confirms that follow-on directives are rejected, that mixing with other expectations is illegal, and that `-E` with real expected diagnostics should not spuriously complain.

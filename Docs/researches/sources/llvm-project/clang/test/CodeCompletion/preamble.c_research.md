# Research: sources/llvm-project/clang/test/CodeCompletion/preamble.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/preamble.c`
Index-based code-completion test in editing mode with a preamble. It includes `some_struct.h`, declares `struct X x;`, and completes `x.`; the check ensures preamble reuse still exposes member `m` correctly.

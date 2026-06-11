# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-loc-and-stmt.c

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-loc-and-stmt.c`
C parser/statement-placement test for `loop`. It rejects directive use at file scope, on declarations, in struct member lists, and before non-`for` statements, while accepting a normal `for` loop inside a function. The integration role is basic but important: it locks down statement-context parsing before semantic loop analysis runs.

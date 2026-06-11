# Research: sources/llvm-project/clang/test/SemaOpenACC/parallel-loc-and-stmt.c

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/parallel-loc-and-stmt.c`
C placement/statement-context tests for `parallel`, `serial`, and `kernels`. The file rejects these constructs at file scope and within struct member declarations, shows current C parsing behavior for a construct before a declaration (`expected expression`), validates nesting and association with statements/loops, and diagnoses missing associated statements. This is foundational parser coverage for compute constructs in C mode.

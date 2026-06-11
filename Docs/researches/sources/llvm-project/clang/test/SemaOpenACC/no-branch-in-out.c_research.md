# Research: sources/llvm-project/clang/test/SemaOpenACC/no-branch-in-out.c

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/no-branch-in-out.c`
Control-flow safety test for C OpenACC compute/combined constructs with `-fnamed-loops`. It rejects `break`, `continue`, `return`, `goto`, computed `goto`, switch-case fallthrough into a construct (Duff’s-device style), and labeled `break/continue` when they cross into or out of `parallel`, `serial`, `kernels`, or their `... loop` combined forms; notes are attached to the enclosing construct that establishes the forbidden boundary. Integration-wise this exercises Clang’s branch-scope tracking over many statement kinds, with highest risk in unusual label/indirect-goto paths.

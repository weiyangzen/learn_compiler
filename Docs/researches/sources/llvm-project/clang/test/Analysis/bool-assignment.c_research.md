# Research: sources/llvm-project/clang/test/Analysis/bool-assignment.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/bool-assignment.c`
Purpose: checker coverage for assignments to real `bool`/`_Bool` vs pseudo-boolean typedefs `BOOL` and `Boolean`, including tainted input. Key symbols/config: `alpha.core.BoolAssignment`, `optin.taint`, `scanf`, many initialization/assignment branches. Integration role: documents current policy that C/C++ bool conversions no longer warn, while 8-bit pseudo-bools still do. Risk/study note: comments note a semantic tradeoff, so this is partly policy lock-in.

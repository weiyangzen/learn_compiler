# Research: sources/llvm-project/clang/test/Analysis/unreachable-code-path.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unreachable-code-path.c`
- `Purpose:` Mixed CFG-level and path-sensitive unreachable-code regression suite.
- `Key symbols/config:` Covers unreachable switch statements, dead labels, infinite loops, null checks after guaranteed dereference, false-positive suppressions for constants/macros, inlined calls, switch defaults, and declaration corner cases.
- `Dependencies/integration:` Uses `core`, `deadcode.DeadStores`, and `alpha.deadcode.UnreachableCode`.
- `Risks/study notes:` Multiple tests guard against duplicate reporting and against divergence between the CFG and the ExplodedGraph.

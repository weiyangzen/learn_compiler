# Research: sources/llvm-project/clang/test/SemaCXX/goto.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/goto.cpp`
Purpose: exercises label lookup, shadowing by variables named `end`, block-local labels, goto across object lifetimes, and interactions with blocks/lambdas. Symbols/config: global `end`, namespace `N`, functions `h`, `h2`, `rdar9135994`, `PR9495`, `PR10620`, `test12`, plus `extern "C" void exit(int);`. Dependencies/integration: semantic control-flow diagnostics and name lookup for labels versus ordinary identifiers. Risks/study: important negative cases are jumping past initialization/destruction boundaries and ensuring object lifetime notes attach to the right declaration.

# Research: sources/llvm-project/clang/test/Modules/suggest-include.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/suggest-include.cpp`
- Purpose: validates fix-it / diagnostic suggestions for missing includes when declarations are reachable only through textual or private headers in a moduleized include tree.
- Important symbols/configuration: probes `usetextual1/2`, `textual3/4/5`, and `private1/2/3`; comments distinguish when Clang should suggest `#include` versus when it must not.
- Dependencies/integration: imports the module by including `empty.h` from `Inputs/suggest-include`, then exercises notes originating from several textual/private headers.
- Risks/study notes: especially relevant for diagnostic UX; private header cases intentionally avoid exposing internal include paths even when a declaration exists in the imported module.

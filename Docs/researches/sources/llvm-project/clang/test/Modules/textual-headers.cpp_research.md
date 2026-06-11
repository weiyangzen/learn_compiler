# Research: sources/llvm-project/clang/test/Modules/textual-headers.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/textual-headers.cpp`
- Purpose: tests strict declaration-use enforcement for textual and private headers under modules.
- Important symbols/configuration: `-fmodules-strict-decluse`, `-fmodule-name=XG`, macros `GIMME_A_K`, `GIMME_AN_L`, `GIMME_AN_M`, and includes of `k.h`, `l.h`, `m2.h`, `m.h`.
- Dependencies/integration: relies on `Inputs/declare-use`; the final `const int g = k + l;` shows what remains usable despite earlier errors.
- Risks/study notes: distinguishes two failure classes: indirect module dependency violations (`l.h`, `m2.h`) and private-header access (`m.h`); useful for studying module dependency hygiene.

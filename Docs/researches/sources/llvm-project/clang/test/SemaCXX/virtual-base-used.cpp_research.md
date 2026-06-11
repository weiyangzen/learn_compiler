# Research: sources/llvm-project/clang/test/SemaCXX/virtual-base-used.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/virtual-base-used.cpp`
Purpose: checks when implicit constructors/destructors of classes with virtual bases are first required, and how inaccessible member destructors propagate deletion/diagnostics under Itanium vs MS ABI and C++98 vs C++11. Important symbols are `NoDestroy`, virtual base lattice `A/B/D`, `E/F/G`, `H/I/J`, plus ABI-conditioned globals forcing odr-use. Integration role: Sema + ABI-sensitive “used” analysis for special members and override legality. Risks/study notes: MS ABI diverges because key functions do not apply, and newer language modes convert many older access errors into “implicitly deleted” diagnostics.

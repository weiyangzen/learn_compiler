# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-nocfg.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-nocfg.cpp`
- Purpose: large coverage file for non-CFG and CFG/tu-enhanced lifetime safety diagnostics over custom owner/pointer types, STL views/iterators, temporaries, lifetimebound calls, and many regression cases.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; verify groups `expected`, `cfg`, `tu`; core modeled types are `MyIntOwner`, `MyIntPointer`, `MyLongOwnerWithConversion`, `MyLongPointerFromConversion`; many namespaces and GH issue reproductions.
- Dependencies/integration: exercises statement-local analysis, CFG analysis, and TU inference together; depends heavily on STL lifetime models (`vector`, `optional`, `unique_ptr`, iterators, `find`, `data`, `any_cast`, range-for, `reference_wrapper`).
- Risks/study notes: the file contains many `FIXME`/`TODO` markers that effectively document current blind spots: nested owners/containers, some global-init cases, reference_wrapper returns, field-granularity precision, and transparent-view modeling. It is the main behavioral spec for current lifetime diagnostics breadth.

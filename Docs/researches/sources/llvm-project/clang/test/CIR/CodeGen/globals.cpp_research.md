# Research: sources/llvm-project/clang/test/CIR/CodeGen/globals.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/globals.cpp`
- Purpose: verifies constant initialization of globals from object addresses, function addresses, multi-dimensional array element addresses, and boolean scalars/arrays.
- Important symbols: `var`, `constAddr`, `f`, `constFnAddr`, `arr`, `constArrAddr`, `bool_global`, `boolArr_global`.
- Dependencies/integration: CIR uses `#cir.global_view` offsets; LLVM parity shows raw pointer constants and byte-offset GEPs.
- Risks/study notes: array-address test is useful for offset computation; it also highlights that LLVM’s constant folder may infer flags (`inbounds`, `nuw`) not present textually in CIR.

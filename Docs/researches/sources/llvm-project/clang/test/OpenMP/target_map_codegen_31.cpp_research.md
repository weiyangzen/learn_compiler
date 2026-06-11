# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_31.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_31.cpp`
- Purpose: tests `present` interaction with mixed struct-member mappings, including whether a containing struct entry inherits `present` when some members use it, and with `always close present`.
- Important symbols/configuration: macro variants `USE` vs no `USE`; `CK31A` prefixes; `struct ST { int i; int j; }`; `explicit_maps_single(int ii)` with a complex multi-clause map over `st1`, `st2`, and scalar `a`; second region uses `map(always close present tofrom : a)`.
- Dependencies: depends on map-type flag encoding, struct-member `MEMBER_OF_n` entries, and dead-code-sensitive outlined function signatures (`USE` controls whether mapped values are actually consumed).
- Integration role: checks metadata generation more than dataflow, ensuring `present` propagates into target-param aggregate entries and coexists with `tofrom`, `always`, and `close`.
- Risks: heavily encoded constants and `USE`/`NOUSE` bifurcation make this brittle; even small changes in whether unused captures are elided can alter expected calls.
- Study notes: region 00 is the main case. It shows a containing struct entry with zero size plus member entries carrying different flag sets. Compare `CK31A-USE` and `CK31A-NOUSE` to see how actual use changes the outlined call signature but not the map table shape.

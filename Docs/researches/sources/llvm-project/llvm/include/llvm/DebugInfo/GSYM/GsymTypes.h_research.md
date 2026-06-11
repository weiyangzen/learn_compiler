# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymTypes.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymTypes.h`
Defines `gsym_strp_t` as the in-memory string-offset type. The note in comments matters: serialized offset widths are version-dependent even though the C++ type is always `uint64_t`. Integration role is type unification across GSYM APIs. Study note: this decoupling explains why `FileWriter`/`GsymDataExtractor` still need explicit serialized string-offset sizes.

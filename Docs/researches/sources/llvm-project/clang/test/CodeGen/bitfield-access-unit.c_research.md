# Research: sources/llvm-project/clang/test/CodeGen/bitfield-access-unit.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bitfield-access-unit.c`
Purpose: tests the choice of storage unit size for adjacent bitfields on targets with cheap vs expensive unaligned access, plus 32-bit vs 64-bit ABIs. Key structs `A`..`H` and `A64`..`C64` verify when Clang coalesces fields into `i16`/`i32`/`i64` units versus splitting them, with `LAYOUT-FLEX`, `LAYOUT-STRICT`, and Darwin-specific prefixes encoding policy differences. Integration role: guards the heuristics that trade fewer accesses against alignment legality/performance, including interaction with `packed`, explicit alignment, and mixed field base types. Risk/study note: `H` is especially useful because it shows “strict” mode keeping a 24-bit storage size instead of widening to 32 bits.

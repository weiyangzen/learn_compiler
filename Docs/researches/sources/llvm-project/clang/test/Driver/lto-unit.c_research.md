# Research: sources/llvm-project/clang/test/Driver/lto-unit.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/lto-unit.c`
Purpose: verifies when the driver emits `-flto-unit` for full and thin LTO, including the PS4 `-funified-lto` special case where thin unified LTO suppresses it. Integration role: encodes LTO unit-generation policy at driver level. Study note: this is almost entirely about one flag’s presence/absence matrix.

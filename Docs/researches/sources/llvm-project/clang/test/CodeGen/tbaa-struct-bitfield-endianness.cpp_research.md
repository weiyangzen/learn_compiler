# Research: sources/llvm-project/clang/test/CodeGen/tbaa-struct-bitfield-endianness.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-struct-bitfield-endianness.cpp`
Purpose: verifies `!tbaa.struct` slices for a struct containing bitfields remain consistent across little- and big-endian AArch64. `copy` lowers to `llvm.memcpy` with explicit field ranges for bitfield storage, `f5`, and `f6`. Risk is endianness leaking into byte-range metadata and confusing later optimizations.

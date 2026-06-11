# Research: sources/llvm-project/clang/test/CIR/CodeGen/bitfields_be.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfields_be.c`
- Purpose: big-endian bitfield layout and masking regression test on `aarch64_be`.
- Important symbols/config: `struct S { int a:4; int b:11; int c:17; }`, `init`, `load`; triple is `aarch64_be-unknown-linux-gnu`.
- Dependencies/integration: checks that CIR still uses abstract `get_bitfield`/`set_bitfield`, while LLVM masks/shifts differ from little-endian expectations. This is important target-specific lowering coverage.
- Risks/study notes: endian-sensitive tests are high value because layout bugs often pass on x86. Compare `and/or` constants here against little-endian files to see which responsibility belongs to data layout vs generic bitfield logic.

# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-endianness.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-endianness.c`
- Purpose: Verifies that `vget_lane`/`vgetq_lane` lane numbering is mapped correctly in IR for little-endian vs big-endian Arm targets.
- Important symbols/config: Separate `LE` and `BE` check prefixes; functions cover `int32x4_t`, `int32x2_t`, and `int64x2_t` lane extraction.
- Dependencies: `<arm_neon.h>`; plain LLVM `extractelement`; target triples differ only by endianness (`armv8a...` vs `armebv8a...`).
- Integration role: Captures ABI-visible lane-index semantics, which matter for source-level intrinsic correctness independent of backend instruction selection.
- Risks: Coverage is narrow and focused on lane extraction only. The `int64x2_t` cases show no endian-dependent remap, so maintainers must not overgeneralize from 32-bit lanes.
- Study notes: The key observation is that 32-bit lane numbering flips within 64-bit chunks on BE in these tests, while 64-bit lane extraction stays stable.

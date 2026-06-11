# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v68-128B.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v68-128B.c`
Purpose: Hexagon v68 HVX 128-byte CodeGen test for a few new multiply builtins.

Important symbols/configuration: `RUN` enables `-target-cpu hexagonv68 -target-feature +hvxv68 -target-feature +hvx-length128b`; typedefs `HEXAGON_Vect1024` and `HEXAGON_Vect2048`. `test0`-`test3` check `v6mpyhubs10_128B`, `v6mpyhubs10_vxx_128B`, `v6mpyvubs10_128B`, and `v6mpyvubs10_vxx_128B`.

Dependencies: v68 HVX builtin declarations and LLVM Hexagon `.128B` intrinsics with and without the extra accumulator/input vector (`vxx`) operand.

Integration role: Confirms that the new v68-only opcodes select the correct intrinsic variant and preserve the visible immediate operand in IR.

Risks: Extremely targeted. It does not test non-128B forms, invalid immediates, or any semantic interaction between `Vxx`, `Vuu`, and `Vvv`.

Study notes: The `vxx` suffixed builtins are the accumulator/seeded forms; the plain forms produce a new `Vect2048` directly. The literal immediates `0`-`3` are part of the signature being preserved in lowering.

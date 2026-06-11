# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v67-audio.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v67-audio.c`
Purpose: Hexagon v67 audio-extension CodeGen test.

Important symbols/configuration: Two `RUN` lines target both `hexagonv67` and `hexagonv67t` with `+audio`. Functions `test1`-`test22` cover `M7` complex multiply families (`dcmpyrw`, `dcmpyrwc`, `dcmpyiw`, `dcmpyiwc`, their `.acc` and `.rnd` variants), `A7` rounding/clipping (`croundd`, `clip`, `vclip`), and `M7.vdmpy`.

Dependencies: Audio feature-gated builtin definitions and LLVM Hexagon intrinsics under `M7` and `A7`.

Integration role: Verifies that enabling `+audio` exposes the expected builtin surface and that each builtin maps to the correct intrinsic spelling for both v67 CPU variants.

Risks: This is intrinsic-selection coverage only. Immediate constraints are only lightly exercised with visible literal `0` arguments, and no negative tests check feature gating failures.

Study notes: The file distinguishes 64-bit accumulator-returning complex ops from 32-bit rounded result ops. The `.acc` cases confirm three-operand accumulation forms rather than separate add-after-multiply lowering.

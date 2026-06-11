# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshlu.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshlu.c`
Purpose: tests `svqshlu_n_*`, the saturating signed-to-unsigned left-shift-by-immediate builtins, across `_z`, `_m`, and `_x` predication styles. It verifies lowering to `llvm.aarch64.sve.sqshlu.*` with constant immediates encoded directly.

Important symbols/configuration: same macro setup and C/C++ overloaded-form coverage as adjacent files. Unlike `qshl`, these wrappers take only signed input vectors plus an immediate, and the tested immediates include both `0` and width-max values (`7`, `15`, `31`, `63`).

Dependencies/integration role: depends on `<arm_sve.h>` and Clang’s mapping of signed-source/unsigned-result saturating shifts to the dedicated `sqshlu` intrinsic family. It also checks that predicated `_z` still emits explicit zeroing before the intrinsic call.

Risks/study notes: the valid-immediate edges are the main thing being pinned down here. The file is useful for studying how immediate-only predicated builtins differ from vector-shift forms: there is no splat vector, just a raw `i32` immediate in the intrinsic call.

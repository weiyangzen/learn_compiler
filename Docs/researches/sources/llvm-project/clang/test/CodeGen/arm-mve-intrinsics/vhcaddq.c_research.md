# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vhcaddq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vhcaddq.c`
Purpose: tests complex halving add intrinsics with fixed rotations of 90 and 270 degrees, including `_x` and `_m` predicated forms. Important symbols are `vhcaddq_rot90*` / `rot270*`; the check lines show lowering to `llvm.arm.mve.vcaddq*` with two leading mode integers that encode operation kind and rotation. Dependencies are `arm_mve.h`, MVE FP enablement, and predicate materialization helpers. Integration role: it validates that the frontend’s rotation-specific APIs collapse onto one backend intrinsic family with different constant mode operands and different inactive-lane handling. Risk: because rotation is represented only as a numeric flag in IR, a swapped constant would silently test the wrong semantic unless carefully reviewed. Study note: this is a compact example of “surface API explosion, backend opcode compression” in the MVE frontend.

# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-vcvtX.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vcvtX.c`
- Purpose: Covers NEON directed float-to-int conversion intrinsics for all four rounding modes shown here: away, nearest, plus-infinity, minus-infinity.
- Important symbols/config: `vcvta*`, `vcvtn*`, `vcvtp*`, `vcvtm*` for signed and unsigned, 2-lane and 4-lane float32 inputs.
- Dependencies: `<arm_neon.h>`; LLVM intrinsics `llvm.arm.neon.vcvtas`, `vcvtau`, `vcvtns`, `vcvtnu`, `vcvtps`, `vcvtpu`, `vcvtms`, `vcvtmu`.
- Integration role: Verifies each source intrinsic maps to a distinct backend-facing conversion intrinsic, preventing accidental collapse to generic `fptosi/fptoui` semantics.
- Risks: Only float32 source vectors are present; scalar, float64, or FP16 conversion families are out of scope here.
- Study notes: This file pairs naturally with the rounding files: there the output stayed floating-point, here the directed rounding mode is embedded in float-to-int conversion intrinsic selection.

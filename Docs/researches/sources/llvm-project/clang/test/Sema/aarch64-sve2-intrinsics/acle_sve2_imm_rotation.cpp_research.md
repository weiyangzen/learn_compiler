# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_rotation.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_rotation.cpp`
Rotation-immediate validator for complex SVE2 intrinsics. `test_90_270` checks `svcadd/svqcadd` only allow `90` or `270`, while `test_0_90_180_270` covers `svcdot`, `svcmla`, `svqrdcmlah`, and lane variants that accept the full quarter-turn set. Integration is purely semantic checking over `<arm_sve.h>` declarations; risk is message exactness because these diagnostics use enumerated-value wording rather than range wording.

# Research: sources/llvm-project/llvm/lib/Target/ARM/MVETailPredication.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MVETailPredication.cpp`
Purpose: IR-level `LoopPass` that replaces `llvm.get.active.lane.mask` patterns in vectorized loops with ARM MVE `VCTP` intrinsics so later backend passes can generate DLSTP/WLSTP/LETP-style tail-predicated loops.

Important symbols/configuration:
- Global option `tail-predication` with enabled/disabled/forced modes, including reduction-policy variants.
- `MVETailPredication::runOnLoop` requires `ScalarEvolution`, `LoopInfo`, `TargetPassConfig`, and `TargetTransformInfo`.
- Core logic: `TryConvertActiveLaneMask`, `IsSafeActiveMask`, `InsertVCTPIntrinsic`.

Dependencies:
- Relies heavily on `ScalarEvolution`/`SCEVAddRecExpr` reasoning, loop preheaders, hardware-loop setup intrinsics (`start_loop_iterations`, `test_start_loop_iterations`), and ARM subtarget feature checks (`hasMVEIntegerOps`, `hasV8_1MMainlineOps`).
- Uses `SCEVExpander` to materialize the start count.

Integration role:
- This is the IR-front half of ARM tail predication. It converts vectorizer-emitted active-lane-mask idioms into ARM-specific intrinsics, leaving final machine lowering to later ARM backend passes.
- Builds a `Processed` PHI in the loop header and rewrites mask users to `arm_mve_vctp{8,16,32,64}` intrinsics.

Risks:
- Safety is conservative unless forced: exact vector width, induction step, loop membership, overflow/non-negativity, and start alignment must all match expected forms.
- Any mismatch between hardware-loop trip count and active-lane-mask element count blocks transformation.
- Forced modes can bypass overflow proof, which the comments mark as potentially unsafe.

Study notes:
- The key proof is that the loop’s vector-trip formulation matches `ceil(ElemCount / VF)`.
- The pass is best understood as pattern recognition on vectorized hardware-loop IR, not as a general predication optimizer.

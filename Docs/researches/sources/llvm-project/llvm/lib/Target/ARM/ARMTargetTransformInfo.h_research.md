# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMTargetTransformInfo.h

Source group: `group-006486-81d24947d922`
Grouped report: `Docs/researches/groups/group-006486-81d24947d922_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetTransformInfo.h`
- Purpose: Declaration of `ARMTTIImpl`, the ARM-specific `BasicTTIImplBase` specialization that exposes cost/legality/query overrides to LLVM’s `TargetTransformInfo` interface.
- Important symbols/configuration:
  - `TailPredication::Mode` and `TPLoop::MemTransfer` enums define ARM-specific policy knobs referenced by implementation code and passes.
  - `ARMTTIImpl` stores `const ARMSubtarget *ST` and `const ARMTargetLowering *TLI`; constructor binds them from `ARMBaseTargetMachine` and `Function`.
  - `InlineFeaturesAllowed` is a large `FeatureBitset` whitelist controlling which ARM subtarget feature differences are tolerable for inlining.
  - Public overrides cover interleaving, masked memory legality, register counts/bit widths, immediate/cast/arithmetic/memory/shuffle costs, reduction costs, loop unrolling/peeling/hardware loops, call lowering, vectorization pressure, wide branches, operand sinking, and global-array padding.
  - Inline helper `isVREVMask` recognizes shuffle masks equivalent to ARM `VREV` instructions for block sizes 16/32/64 bits.
- Dependencies:
  - Depends on ARM target headers (`ARM.h`, `ARMSubtarget.h`, `ARMTargetMachine.h`) and generic LLVM analysis/codegen interfaces (`TargetTransformInfo`, `BasicTTIImpl`, IR types/functions/constants).
  - The interface is tightly coupled to LLVM’s cost model types such as `InstructionCost`, `ElementCount`, `MemIntrinsicCostAttributes`, `TailFoldingInfo`, and `HardwareLoopInfo`.
- Integration role:
  - This header is the contract consumed by the rest of LLVM’s optimization pipeline; it advertises exactly which ARM-specific decisions override generic TTI behavior.
  - `InlineFeaturesAllowed` is especially important because it constrains cross-function optimization safety at subtarget-feature granularity.
- Risks:
  - The whitelist bitset is long and easy to desynchronize from actual architectural incompatibilities; mistakes here can enable invalid inlining across incompatible ARM/Thumb/FP modes.
  - The class surface is broad; adding/changing overrides without consistent implementation updates can skew vectorizer/unroller/legalizer behavior.
  - `isVREVMask` assumes fixed element-size cases and optimistic handling of leading `undef`; consumers must ensure masks/types are already validated.
- Study notes:
  - Use this file as the map of ARM TTI responsibilities, then inspect the `.cpp` implementations for the decision logic.
  - The most important structural clues are the stored `ST`/`TLI` handles, the inlining feature whitelist, and the groupings of overrides by scalar, vector, memory, and loop-transform domains.

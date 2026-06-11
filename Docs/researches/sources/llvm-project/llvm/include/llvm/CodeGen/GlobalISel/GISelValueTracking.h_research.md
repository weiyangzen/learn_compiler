# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelValueTracking.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelValueTracking.h`
- Purpose: declares a GlobalISel value-analysis utility for known bits, sign bits, alignment, valid shift ranges, and floating-point class information on MIR registers.
- Important symbols/configuration: `GISelValueTracking` stores `MF`, `MRI`, `TargetLowering`, `DataLayout`, `MaxDepth`; key APIs include `getKnownBits`, `computeNumSignBits`, `computeKnownAlignment`, `getValidShiftAmountRange`, and `computeKnownFPClass`.
- Dependencies: tied to `GISelChangeObserver`, `MachineFunctionPass`, new PM analysis APIs, `KnownBits`, `KnownFPClass`, `APInt/APFloat`, and `TargetLowering`.
- Integration role: analysis service for legalizer/combiner/selector-style optimizations that need bit-level facts without referring back to LLVM IR.
- Risks: recursion depth is bounded by `MaxDepth`, so precision is intentionally incomplete; this header shows a non-caching observer implementation, so users expecting incremental invalidation support need a different subclass/implementation.
- Study notes: there are both legacy and new-pass-manager wrappers; the observer hooks are no-ops here, which is a signal that the base implementation is stateless and recomputes on demand.

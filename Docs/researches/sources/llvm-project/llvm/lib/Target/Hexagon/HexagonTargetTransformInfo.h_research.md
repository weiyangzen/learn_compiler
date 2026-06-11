# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.h

Source group: `group-006516-71c5acc15916`
Grouped report: `Docs/researches/groups/group-006516-71c5acc15916_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.h`
Defines `HexagonTTIImpl`, the Hexagon-specific `TargetTransformInfo` implementation layered on `BasicTTIImplBase`. Its role is to feed Hexagon-aware cost/legality/unrolling/vectorization answers into middle-end optimizations while delegating unspecified behavior to generic TTI.

Important symbols:
- `HexagonTTIImpl(const HexagonTargetMachine*, const Function&)`: binds per-function `HexagonSubtarget` and `HexagonTargetLowering`.
- Helpers `useHVX()`, `isHVXVectorType(Type*)`, `getTypeNumElements(Type*)` indicate the implementation is heavily HVX-aware.
- Scalar hooks: `getPopcntSupport`, `getUnrollingPreferences`, `getPeelingPreferences`, `getPreferredAddressingMode`, cache/prefetch queries.
- Vector hooks: register counts/widths, interleave factor, minimum VF, multiple cost-model entry points (`getMemoryOpCost`, `getShuffleCost`, `getArithmeticInstrCost`, `getCastInstrCost`, `getVectorInstrCost`, etc.), masked memory legality, reduction expansion, lookup table decision.

Configuration/policy visible in-header:
- `shouldMaximizeVectorBandwidth()` always `true`.
- `supportsEfficientVectorElementLoadStore()` and `prefersVectorizedAddressing()` always `false`.
- `enableInterleavedAccessVectorization()` always `true`.
- `hasBranchDivergence()` and `enableAggressiveInterleaving()` always `false`.
- `getPartialReductionCost` returns `InstructionCost::getInvalid()`, explicitly declining a model there.

Dependencies and integration:
- Tied to `HexagonSubtarget`, `HexagonTargetLowering`, `HexagonTargetMachine`, LLVM TTI interfaces, and IR `Function`.
- This header is the contract for the corresponding `.cpp`; it is central to loop/vectorizer/codegen-prep heuristics for Hexagon.

Risks/study notes:
- Many profitability/legality decisions hinge on out-of-line implementations not shown here; this header alone mainly exposes optimization surface area.
- Constant inlined answers can strongly bias vectorizer behavior; verify them against actual HVX/scalar hardware constraints when studying regressions.
- `getTypeNumElements` explicitly assumes scalar/vector-only callers; misuse on aggregates would be invalid by contract.

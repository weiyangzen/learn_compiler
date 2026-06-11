# Research: sources/llvm-project/llvm/include/llvm/IR/ProfDataUtils.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ProfDataUtils.h`

Purpose: utility surface for reading, validating, constructing, scaling, and preserving profiling metadata attached to IR instructions and functions.

Important symbols/configuration:
- `MDProfLabels` centralizes metadata label strings such as `BranchWeights`, `ValueProfile`, and `FunctionEntryCount`.
- Global knob `ProfcheckDisableMetadataFixes` affects behavior of some helpers, notably arithmetic in `getDisjunctionWeights` and gating in `applyProfMetadataIfEnabled`.
- Core query/extraction APIs: `hasProfMD`, `isBranchWeightMD`, `hasBranchWeightMD`, `hasValidBranchWeightMD`, `getBranchWeightMDNode`, `extractBranchWeights`, `extractProfTotalWeight`.
- Mutation APIs: `setBranchWeights`, `setFittedBranchWeights`, `scaleProfData`, `setExplicitlyUnknownBranchWeights`, `setExplicitlyUnknownFunctionEntryCount`.
- Weight normalization helpers: `fitWeights`, `downscaleWeights`, `calculateCountScale`, `scaleBranchCount`.
- Loop-profile hook: exported `LLVMLoopEstimatedTripCount` metadata key.
- Conditional metadata application helper: `applyProfMetadataIfEnabled(Value *V, function_ref<void(Instruction *)>)`.

Dependencies:
- IR metadata classes (`Metadata`, `MDNode`, `Instruction`, `Function`, `Value`).
- `CommandLine` for the global profiling knob.
- `SmallVector`, `ArrayRef`, `function_ref`, type traits.

Integration role:
- This is a shared utility layer for profile-preserving transforms and passes that need to move branch weights correctly or mark profile information as explicitly unknown instead of silently dropping it.
- It bridges raw metadata representation and pass-level intent.

Risks:
- Metadata validity is semantic, not just presence; this header explicitly distinguishes “has branch weights” from “has valid branch weights”.
- Several APIs mutate profile metadata and can change optimization behavior if used incorrectly.
- “Explicitly unknown” metadata is intentionally diagnostic/preservation-oriented; overusing it could mask pass bugs if added by default.
- Some helpers downscale 64-bit counts to 32-bit weights, so precision loss is expected.

Study notes:
- The most important conceptual distinction is among absent profile data, valid concrete weights, and explicitly unknown weights.
- `getDisjunctionWeights` documents the probability model for combining `b1 || b2`; it is a useful example of how this utility layer encodes profile algebra.
- `applyProfMetadataIfEnabled` is the policy-safe entry point for passes that should respect the profiling-disable knob.

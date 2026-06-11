# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeHelper.cpp

Source group: `group-006440-3b9dd55ae405`
Grouped report: `Docs/researches/groups/group-006440-3b9dd55ae405_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeHelper.cpp`
- Purpose: concrete lowering engine behind AMDGPU register-bank legalization rules. It maps rule-selected operand bank/type requirements onto MIR edits and, when necessary, replaces unsupported generic ops with bank-compatible instruction sequences.
- Entry flow: `findRuleAndApplyMapping` fetches a rule set, selects a `RegBankLLTMapping`, applies destination and source mappings (`applyMappingDst` / `applyMappingSrc`), accumulates waterfall requirements in `WaterfallInfo`, then invokes `lower`.
- Waterfall support: `executeInWaterfallLoop` expands divergent VGPR operands needed in SGPR form into a loop over distinct lane values using `READFIRSTLANE`, equality comparisons, ballot, save/restore `EXEC`, and `SI_WATERFALL_LOOP`. It can wrap single instructions or larger call-stack-adjustment ranges.
- Major lowering families:
  - load reshaping: `splitLoad`, `widenLoad`, `widenMMOToS32`
  - boolean/VCC/legal-ext lowering: `lowerVccExtToSel`, `UniExtToSel`, `VgprToVccCopy`
  - bitfield and arithmetic decomposition: `lowerV_BFE`, `lowerS_BFE`, `lowerUniMAD64`, `lowerSplitTo32`, `lowerSplitTo32Mul`, `lowerSplitTo16`, `lowerSplitTo32Select`, `lowerSplitTo32SExtInReg`, `lowerSplitBitCount64To32`
  - packed/unpacked uniform SGPR vector handling: `unpack{Z,S,A}Ext`, `lowerUnpackBitShift`, `lowerUnpackMinMax`, `lowerUnpackAExt`
  - vector-element fallback: `lowerExtrVecEltToSel`, `lowerExtrVecEltTo32`, `lowerInsVecEltToSel`, `lowerInsVecEltTo32`
  - abs lowering: `lowerAbsToNegMax`, `lowerAbsToS32`
  - image/BVH resource operand rebanking: `applyRegisterBanksVgprWithSgprRsrc`
- Mapping mechanics: `getTyFromID`, `getBTyFromID`, and `getRegBankFromID` decode rule IDs into LLTs/banks. `applyMappingDst` may rewrite defs to temporary VCC/SGPR/VGPR/AGPR forms and insert recovery copies or readanylane materialization. `applyMappingSrc` inserts copies, extends, readfirstlane, or marks operands for waterfall.
- Integration role: this is the AMDGPU-specific bridge between abstract register-bank rules and realizable MIR, using `MachineUniformityInfo`, `RegisterBankInfo`, subtarget features, and generic MIR builder/CSE infrastructure.
- Risks/limits: many paths assume exact type shapes and bank assignments with heavy `assert` usage; unsupported cases call `reportGISelFailure`; some lowering choices are explicitly conservative or TODO-marked (for example AGPR support in waterfalling, richer load shapes, and some optimization opportunities).
- Study notes: the highest-value functions are `executeInWaterfallLoop`, `applyMappingDst`, `applyMappingSrc`, and `lower`. The rest are targeted legalization recipes keyed by `RegBankLLTMapping::LoweringMethod`.

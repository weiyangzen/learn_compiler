# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeRules.cpp

Source group: `group-006441-dd2b71ad352d`
Grouped report: `Docs/researches/groups/group-006441-dd2b71ad352d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeRules.cpp`
Implements the AMDGPU GlobalISel register-bank legalization rule engine and materializes the full rule table for generic opcodes and AMDGPU intrinsics. The core job is: given a `MachineInstr`, its operand LLTs, and uniform/divergent information, return a `RegBankLLTMapping` plus an optional `LoweringMethodID` for cases that require instruction rewriting.

Important symbols and logic:
- `isAnyPtr`, `LLTToId`, `LLTToBId`: normalize LLTs into compact predicate IDs used by fast lookup.
- `matchUniformityAndLLT`: large switch that encodes the visible type/uniformity vocabulary (`S32`, `UniP1`, `DivB128`, `BRC`, etc.), including SGPR/VGPR-class existence checks via `SIRegisterInfo`.
- `PredicateMapping::match`: checks operand-by-operand predicate IDs, then an optional higher-level lambda.
- `SetOfRulesForOpcode::findMappingForMI`: first tries fixed-slot “fast rules” keyed from operand 0 type/uniformity, then falls back to linear scan of “slow rules”.
- Local `Predicate` wrapper: composes lambda predicates with `&&`, `||`, `!` by building a small jump-table-like representation instead of nesting lambdas.
- `RegBankLegalizeRules` constructor: a very large declarative table driven by `addRulesForGOpcs` / `addRulesForIOpcs`, with subtarget feature gates (`hasVMulU64Inst`, `hasSALUFloatInsts`, `hasScalarDwordx3Loads`, etc.) and memory-operand predicates (`isUL`, alignment, volatility, atomicity, address space).

Dependencies visible here:
- Uses `MachineUniformityInfo` and `MachineRegisterInfo` heavily.
- Depends on `GCNSubtarget` feature queries to enable/disable mappings.
- Reads `MachineMemOperand` properties for load/store legalization.
- Uses `GIntrinsic`/`Intrinsic::ID` and AMDGPU address space constants.

Integration role:
- This is the policy layer between initial bank assignment and instruction selection. It defines when uniform values stay in SGPRs, when they must move to VGPR/VCC, when waterfall/readfirstlane handling is needed, and when legalization must split/widen/scalarize an operation.

Risks and study notes:
- Fast rules are strict: once enabled for an opcode, a missing slot returns `InvalidMapping` and does not fall back to slow rules.
- The constructor is monolithic; adding a new predicate/apply/lowering enum requires synchronized updates across the header, `matchUniformityAndLLT`, fast-slot mapping, and table entries.
- `DivBRC`’s comment says it checks for a VGPR class, but the visible code calls `getSGPRClassForBitWidth`; that mismatch is worth validating.
- Memory rules are sensitive to MMO flags and alignment; small predicate changes can reroute loads between scalar loads, vector loads, widening, or splitting.

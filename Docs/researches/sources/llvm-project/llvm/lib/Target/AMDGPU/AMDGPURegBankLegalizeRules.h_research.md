# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeRules.h

Source group: `group-006441-dd2b71ad352d`
Grouped report: `Docs/researches/groups/group-006441-dd2b71ad352d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeRules.h`
Declares the rule DSL and data model used by AMDGPU register-bank legalization. This header is the contract for expressing “if operand types/uniformity look like X, force these destination/source bank mappings and optionally lower with method Y”.

Important symbols/configuration:
- `UniformityLLTOpPredicateID`: predicate vocabulary combining LLT shape and divergence state, including scalars, pointers, vectors, raw bit-width forms, and catch-alls like `DivAnyTy` and `BRC`.
- `RegBankLLTMappingApplyID`: operand actions and bank assertions, including plain bank targets (`Sgpr32`, `Vgpr64`, `Vcc`), modifiers (`UniInVgprS32`, `Sgpr32Trunc`), waterfall/readfirstlane forms, and special aggregates (`VgprV6S32`, `VgprV32S16`).
- `LoweringMethodID`: names the legalization rewrites chosen after matching, such as `SplitLoad`, `WidenMMOToS32`, `ApplyINTRIN_IMAGE`, `ScalarizeToS16`.
- `FastRulesTypes`: defines the small fixed-slot fast-path layouts.
- `RegBankLLTMapping`, `PredicateMapping`, `RegBankLegalizeRule`: the basic rule record types.
- `SetOfRulesForOpcode`: owns slow rules plus the 4-slot uniform/divergent fast tables.
- `RegBankLegalizeRules` and nested `RuleSetInitializer`: compact fluent API for populating opcode/intrinsic rule sets, with alias maps so multiple opcodes can share one rule table.

Dependencies visible here:
- LLVM ADTs (`SmallDenseMap`, `SmallVector`), `std::function`, and forward declarations for machine IR/uniformity types.
- Stores raw pointers to `GCNSubtarget` and `MachineRegisterInfo`, refreshed with `refreshRefs`.

Integration role:
- This header is the reusable description layer consumed by the `.cpp` implementation and by whichever legalization pass asks for `getRulesForOpc`.

Risks and study notes:
- Enum additions are high-maintenance because several `.cpp` switches must stay exhaustive.
- `RuleSetInitializer` asserts on duplicate rule definitions, so aliasing mistakes fail hard.
- `refreshRefs` means instances are reusable across runs, but correctness depends on callers remembering to refresh the stored pointers.

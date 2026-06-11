# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegalizerInfo.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegalizerInfo.h`
- Purpose: defines the declarative legality framework targets use to describe which generic MIR operations are legal and how illegal ones should be transformed.
- Important symbols: `LegalizeActions::LegalizeAction` enum, `LegalityQuery`, `LegalizeActionStep`, predicate/mutation aliases, `LegalizeRule`, `LegalizeRuleSet`, and `LegalizerInfo`. `DisableGISelLegalityCheck` is the main visible configuration switch.
- Important rule-building API: `legalFor`, `legalIf`, `lower`, `lowerIf`, `libcall`, `custom`, `widenScalarIf`, `narrowScalarIf`, `moreElementsIf`, `fewerElementsIf`, `unsupported`, plus convenience combinators like `clampScalar`, `clampScalarOrElt`, `scalarize`, `widenScalarToNextPow2`, `moreElementsToNextPow2`, `clampNumElements`, `clampMaxNumElementsStrict`, and `fallback`.
- Important predicate/mutation namespaces: `LegalityPredicates` provides reusable checks over type shape, element count, pointer-ness, size/alignment, and atomic ordering; `LegalizeMutations` provides reusable type rewrites such as `changeTo`, `changeElementSizeTo`, `widenScalarOrEltToNextPow2`, `moreElementsToNextPow2`, and `scalarize`.
- Dependencies: uses `LLT`, `MachineMemOperand`, `AtomicOrdering`, `TargetOpcodes`, `MCInstrDesc`, `LegacyLegalizerInfo`, and `MachineRegisterInfo`. `LegalizerInfo::legalizeCustom` and `legalizeIntrinsic` connect it back to `LegalizerHelper`.
- Integration role: this is the policy layer for GlobalISel legality. Targets populate per-opcode `LegalizeRuleSet`s; legalization queries then produce a `LegalizeActionStep` consumed by the helper. It also supports aliasing action definitions across opcodes for space/perf.
- Risks: free-form lambdas in predicates/mutations are powerful but reduce verifiability; debug-only coverage tracking only catches some gaps. `fallback()` to legacy rules is transitional and can hide split-brain behavior between old and new legality systems.
- Study notes: the file is best understood in three passes: query/action model, reusable predicate/mutation vocabulary, then fluent `LegalizeRuleSet` builder methods. The `verifyTypeIdxsCoverage` and aliasing support show that maintainability and table soundness are major concerns.

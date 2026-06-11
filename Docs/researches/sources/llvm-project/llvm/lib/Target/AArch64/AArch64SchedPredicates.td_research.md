# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedPredicates.td

Source group: `group-006418-6c33edde8bc5`
Grouped report: `Docs/researches/groups/group-006418-6c33edde8bc5_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedPredicates.td`
- **Purpose:** This is the shared predicate toolbox for AArch64 scheduling models: generic opcode classes, operand decoders, alias recognizers, addressing-mode tests, register-form tests, and feature predicates.
- **Important symbols/configuration:** It defines reusable immediate decoders (`CheckExt*`, `CheckShift*`, `CheckMemExt*`), opcode classifiers (`IsArith*`, `IsLogic*`, `IsLoadStoreRegOffsetOp`, ASIMD post-index sets), idiom predicates (`IsCopyIdiomPred`, `IsZeroIdiomPred`, `IsZeroFPIdiomPred`, `IsRORImmIdiomPred`, `IsFastUBFMImmPred`, `IsFastSBFMImmPred`), register-form checks (`IsWFormPred`, `IsXFormPred`, `SameZRegDstSrcPred`), and SME feature predicates.
- **Dependencies/integration:** It bridges scheduler predicates to AArch64 operand decoders via `FunctionMapper = "AArch64_AM::..."` and to target helpers via `CheckFunctionPredicateWithTII`/`TIIPredicate`. Subtarget-specific files like Exynos and Neoverse build directly on these definitions.
- **Notable mechanics:** The file separates structural checks (`CheckOpcode`, `CheckImmOperand`, `CheckSameRegOperand`) from higher-level semantic wrappers (`MCSchedPredicate`, `TIIPredicate`). Large opcode lists classify ASIMD post-index and register-offset forms so subtargets can cheaply branch on addressing mode without duplicating lists.
- **Risks/study notes:** This file is foundational and brittle: many predicates depend on exact operand numbering and exhaustive opcode enumerations, so backend opcode churn can create silent scheduling skew. For study, understand the layering first: low-level `Check*` primitives, then opcode families, then target predicates/idioms that subtarget files consume.

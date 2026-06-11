# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/BuildLibCalls.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BuildLibCalls.h`
- Purpose: declares helpers for creating, validating, and attributing libcalls and overloaded math/runtime calls in optimization/codegen-prep passes.
- Important symbols/config: attribute inference (`inferNonMandatoryLibFuncAttrs`), declaration materialization (`getOrInsertLibFunc` templates), availability checks (`isLibFuncEmittable`, `hasFloatFn`, `getFloatFn`), and a broad set of `emit*` builders for string/memory/stdio/allocation/math/operator-new calls.
- Dependencies/integration: depends on `TargetLibraryInfo`, `DataLayout`, `IRBuilderBase`, and LLVM `LibFunc` classification; central for passes that lower idioms into target-supported library calls.
- Risks/study notes: many helpers assume specific operand/result types in comments rather than typesystem-enforced wrappers; attribute handling distinguishes mandatory vs non-mandatory attrs, and `markRegisterParameterAttributes` is explicitly approximate for simple signatures only.

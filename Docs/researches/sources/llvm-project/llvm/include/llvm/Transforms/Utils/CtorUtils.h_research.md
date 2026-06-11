# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/CtorUtils.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CtorUtils.h`
- Purpose: helper for pruning entries from `llvm.global_ctors`.
- Important symbols: `optimizeGlobalCtorsList(Module&, function_ref<bool(uint32_t, Function*)>)`.
- Dependencies/integration: module-level utility driven by a caller-supplied predicate on ctor priority and function.
- Risks/study notes: since the callback sees only priority and function, any policy requiring more ctor-record fields would need implementation knowledge; changing ctor lists affects startup order semantics.

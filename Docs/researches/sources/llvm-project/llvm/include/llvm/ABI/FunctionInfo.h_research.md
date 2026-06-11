# Research: sources/llvm-project/llvm/include/llvm/ABI/FunctionInfo.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm/ABI/FunctionInfo.h`
- Purpose: C++ ABI-lowering model for function return/argument passing decisions after frontend types have been translated into ABI types.
- Important symbols/config: `ArgInfo` with `Kind` (`Direct`, `Extend`, `Indirect`, `Ignore`) and flags for sign/zero extension, byval, and realignment; `ArgEntry`; `FunctionInfo` storing return info, trailing `ArgEntry` array, calling convention, and optional variadic required-arg count.
- Dependencies/integration: depends on `llvm/ABI/Types.h`, `ArrayRef`, `CallingConv`, `Alignment`, `Casting`, `TrailingObjects`; consumed by `TargetInfo::computeInfo` and likely by frontends/lowerers mapping ABI decisions back to IR.
- Risks/study notes: invariants are enforced via assertions, not type-level separation: indirect args require alignment, extend only applies to integer ABI types, and direct offsets are meaningful only for direct/extend cases. The trailing-objects allocation pattern means `create(...)` is essential; stack/manual construction is not the intended path.

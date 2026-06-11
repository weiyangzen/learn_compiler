# Research: sources/llvm-project/clang/unittests/CodeGen/IRMatchers.h

Source group: `group-006116-e8ecf8755225`
Grouped report: `Docs/researches/groups/group-006116-e8ecf8755225_research.md`

## `sources/llvm-project/clang/unittests/CodeGen/IRMatchers.h`
- Purpose: provides a small IR/metadata pattern-matching DSL used by CodeGen unit tests to search LLVM IR, especially TBAA metadata trees.
- Important symbols: `MatcherContext` maintains a stack of pending entities (`Value`, `Metadata`, `Type`) plus operand indices; matcher hierarchy includes `Matcher`, `EntityMatcher<T>`, `AnyMatcher`, `CondMatcher`, `SavingMatcher`, `SameAsMatcher`, `ConstantIntMatcher`, `InstructionMatcher`, `ValueTypeMatcher`, `NameMetaMatcher`, and `MTupleMatcher`. Builder helpers like `MInstruction`, `MConstInt`, `MMTuple`, `MSameAs`, and `match/matchNext` form the public test DSL.
- Dependencies/integration: tightly coupled to LLVM IR classes (`Instruction`, `MDTuple`, `ValueAsMetadata`, `Type`, `BasicBlock`); used heavily by `TBAAMetadataTest.cpp`.
- Risks/study notes: several paths use `llvm_unreachable` for unknown container kinds, so matcher misuse will hard-fail. Ownership is via `std::shared_ptr`, acceptable for tests but not optimized. `SameAsMatcher` depends on precise stack shape, so understanding `MatcherContext::getQuery()` is key.

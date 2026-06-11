# Research: sources/llvm-project/clang/test/Analysis/inlining/test-always-inline-size-option.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/test-always-inline-size-option.c`
Purpose: validates `ipa-always-inline-size` behavior and recursion cutoffs. Important symbols are `nested1`..`nested5`, `recursive`, `mutuallyRecursive1/2`, and callers that ensure deep but tiny functions inline while recursive paths still terminate. Dependencies are `debug.ExprInspection`, `-analyzer-inline-max-stack-depth=3`, and `ipa-always-inline-size=3`. Study note: this is cost-model coverage, not semantic-value reasoning.

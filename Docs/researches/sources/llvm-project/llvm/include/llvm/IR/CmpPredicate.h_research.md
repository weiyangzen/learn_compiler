# Research: sources/llvm-project/llvm/include/llvm/IR/CmpPredicate.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/CmpPredicate.h`
- Introduces `llvm::CmpPredicate`, a wrapper around `CmpInst::Predicate` plus an extra `HasSameSign` bit for integer compare reasoning.
- The abstraction exists because plain `CmpInst::Predicate` cannot represent “unsigned compare but operands are known same-sign”; this is relevant for optimization precision.
- Key APIs are `hasSameSign()`, `dropSameSign()`, `getMatching()`, `getPreferredSignedPredicate()`, and helpers to derive/swap/invert predicates or extract them from a `CmpInst`.
- Construction asserts that `HasSameSign` is only attached to integer predicates.
- Integration role: this type is consumed by range analysis and compare canonicalization logic, especially where signed/unsigned reasoning can be tightened.
- Risks/study notes: `operator==` between two `CmpPredicate`s is deliberately deleted, forcing callers to use `getMatching()` so canonicalization does not silently discard `samesign` information.

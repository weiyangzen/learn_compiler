# Research: sources/llvm-project/llvm/include/llvm/IR/Constant.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Constant.h`
- Defines `llvm::Constant`, the shared base class for all immutable IR values and constant expressions.
- The class inherits `User`, but the API enforces immutability-by-rebuilding: `handleOperandChange()` reconstructs constants rather than mutating them in place, and `destroyConstant()` tears down uniqued constants when invalidated.
- Important query surface includes null/one/all-ones/min/max tests, FP property tests, element-wise/vector poison-undef inspection, relocation queries, aggregate element extraction, splat detection, `getUniqueInteger()`, `toConstantRange()`, and liveness helpers like `isConstantUsed()`, `hasOneLiveUse()`, `removeDeadConstantUsers()`.
- Static factories include `getNullValue`, `getAllOnesValue`, `getIntegerValue`, plus utility transforms `replaceUndefsWith`, `mergeUndefsWith`, and `isManifestConstant`.
- Integration role: this is the semantic base used by `Constants.h`, constant folding, bitcode/IR serialization, and many optimization passes.
- Risks/study notes: comments stress structural uniquing and special lifetime rules; relocation queries are codegen-oriented despite living in IR, and some APIs return conservative answers or null when exact decomposition is impossible.

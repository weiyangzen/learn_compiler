# Research: sources/llvm-project/llvm/include/llvm/Support/AlwaysTrue.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AlwaysTrue.h`
Provides `getNonFoldableAlwaysTrue()`, a tiny utility that yields a runtime truthy value meant to resist constant folding even under LTO. It only depends on `<cstdlib>` and is used where code wants a predicate that is semantically always true but not provably so to the optimizer. Risk is portability/optimizer subtlety: the guarantee is heuristic, based on compiler ignorance about `getenv()`.

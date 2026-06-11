# Research: sources/llvm-project/clang/test/Index/index-concept-kind.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-concept-kind.cpp`
C++20 concept-kind smoke test. It defines concept `LargeType` and uses it in `template <LargeType T> void f();`, then checks that indexing emits a `concept` declaration kind and a matching concept reference. Study note: the output tags the concept declaration with `lang: C`, which is worth remembering if auditing index-language labeling.

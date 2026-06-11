# Research: sources/llvm-project/clang/test/SemaCXX/annotate-type.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/annotate-type.cpp`
Purpose: tests `[[clang::annotate_type]]` as a type-only attribute: type identity ignores it, overloading/specialization cannot distinguish by it, parameter-pack expansion works, and declaration appertainment is rejected. Important symbols are `is_same`, overloaded `f`, specialized `S2`, and the many invalid declaration contexts. Integration role is type sugar handling and attribute placement diagnostics; study note: this attribute is semantically erased for type equivalence here.

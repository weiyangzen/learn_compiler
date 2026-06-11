# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-traits-undefined-template.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-traits-undefined-template.cpp`
Purpose: verifies that a forward declaration of `std::coroutine_traits<void>` is not enough to form a coroutine. `uses_forward_declaration()` must fail with a missing-definition diagnostic and a note on the forward declaration. Integration role is completeness checking for the traits specialization.
